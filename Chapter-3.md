# Do More With Tweets

Our Twitter clone has very basic functionalities. We are going to add more in the likeness of the actual Twitter app-after all it is a clone :man_shrugging: 

## Re-Tweets and Quote Tweets
In [chapter 1](https://github.com/paayaw0/twitter_clone_api/wiki/Chapter-1#summary-of-data-modeling) we established the relationship a retweet has with a tweet and a user. A tweet can have many retweets but scoped one per user, and a retweet belongs to both a tweet and a user. We have built out the user model yet so we will just focus on tweets for now. This is also similar with quote tweets as well. 

But taking a step back we would realize that a quote tweet is in fact a retweet with content and/or media. A retweet therefore is a tweet that can have neither content or media set to anything. But hold on! Won't this break our earlier validation for tweet? We established earlier on that a valid tweet is a tweet with either attribute set to a value. How do we get around this? We will see in a bit.

We also noted that retweets, just as replies and quotes, are actually tweets. This means it will be the wrong approach to create them as separate entities. The approach will need to involve establishing the relationships as described above but using the same entity tweet.
This is possible with [self-joins](https://guides.rubyonrails.org/association_basics.html#self-joins). This is where you have a situation where an entity has a relationship with itself. Let's see how this is achieved in Rails. First, we write tests. 

We will first test that such an association is defined in the model and then tests the actual association creation.

```ruby
context 'test associations' do
  it { should have_one_attached(:media) }
  it { should have_many(:retweets).dependent(:destroy).class_name('Tweet').with_foreign_key('tweet_id') }
  it { should belong_to(:tweet).optional }
end
```

The above snippet is pretty straight forward and tests the definition and behavior of associations. Essentially, what we expect to have is the tweet should have many retweets, and each retweet will have a reference to the main tweet via a foreign key `tweet_id`

We can go ahead and define the associations in the `Tweet` model.

```ruby
 has_many :retweets, dependent: :destroy, class_name: 'Tweet', foreign_key: 'tweet_id'
 belongs_to :tweet, optional: true
```

We are almost done. Just one thing left. Because we define a foreign key reference in the `has_many :retweets` declaration we need to manually define that in our schema. We do this with a migration like below.

We first use the migration generator 

```
 bin/rails g add_tweet_reference_to_retweets
```
And then in the migration file we add the following code...

```ruby
class AddTweetReferenceToRetweets < ActiveRecord::Migration[7.0]
  def change
    add_column :tweets, :tweet_id, :integer
    add_foreign_key :tweets, :tweets
  end
end
```

Run the migration to add the foreign key to your tweets table

```
  bin/rails db:migrate && bin/rails db:migrate RAILS_ENV=test
```

Now, we can manually test this inside our rails console to verify if we can create retweets.

![Alt text](https://github.com/paayaw0/twitter_clone_api/blob/main/test_retweets.png)

## A small issue with retweets
You will notice that when you try to manually retweet a tweet without content or media attributes set the custom validator against blank tweet kicks in.
![Alt text](https://github.com/paayaw0/twitter_clone_api/blob/main/slight_issue_with_retweets.png)

We can get around this by adding an option to the `validates_with` to specify a proc that evaluates a condition to either `true` or `false`.
We can re-write that line in the `Tweet` model like so:

```ruby
  validates_with TweetValidator, unless: Proc.new { |tweet| tweet.tweet_id.presence }
```

We want to skip the custom validator if tweet_id is present. A tweet object with tweet_id present is a retweet. So this means our system will allow blank tweets to be created so long as the tweet is a retweet.



Now that we can manually create retweets, let's create an endpoint to give users this capability.

As usual, we write tests for this.

We want to test the retweet functionality. This endpoint will be a post request-we are creating a tweet technically but as a retweet. For this to happen, we will need a tweet to exist so we can retweet it. We can create a post endpoint making use of the already `TweetsController`, and in a `before_filter` set up an existing tweet before we create a retweet. 

```ruby
  describe 'POST #retweet' do
    context 'plain retweet' do
      before {
        post "/tweets/#{tweet1.id}/retweets", params: {}.to_json, headers: { 'Content-Type': 'Application/json' }
      }

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end

      it "should return a retweet" do
        expect(json_response['tweet_id']).not_to be_nil
      end
    end

    context 'Quote tweet with some content'
    context 'Quote tweet with just media'
    context 'Quote tweet with both content and media'
  end
```

We then need to go on a setup our routes create the retweet endpoint.

```ruby
  post "/tweets/:id/retweets", to: "tweets#retweet", as: :retweets
```

We then proceed to our `TweetsController` to create the `retweet` method and write out the logic for retweeting

First, add retweet in the before_action filter

```ruby
  before_action :set_tweet, only: %i[show update destroy retweet]
```

And create the retweet method with following code

```ruby
  def retweet
    @retweet = @tweet.retweets.create!(tweet_params)
    json_response(@retweet, :created)
  rescue ActiveRecord::RecordInvalid => e
    json_response({ message: e.message }, :unprocessable_entity)
  end
```

When you run your tests they should all pass.

Let's go ahead and fill out the remaining scenarios.

```ruby
  context 'Quote tweet with some content' do
      valid_params = { content: 'I want to explore the internals of Ruby' }

      before { post "/tweets/#{tweet1.id}/retweets", params: valid_params.to_json, headers: { "Content-Type": 'Application/json' } }

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end

      it 'should return created retweet' do
        expect(json_response['content']).to eq(valid_params[:content])
      end
    end

    context 'Quote tweet with just media' do
      let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
      let!(:valid_params) { { media: image_file } }

      before { post "/tweets/#{tweet1.id}/retweets", params: valid_params, headers: { "Content-Type": 'Application/json' } }

      it 'should successful attach image to retweet' do
        retweet = tweet1.retweets.find(json_response['id'])
        expect(retweet.media).to be_attached
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end
    end

    context 'Quote tweet with both content and media' do
      let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
      let!(:valid_params) { { 
                              media: image_file,
                              content: 'I want to explore the internals of Ruby'
                            } 
                          }

      before { post "/tweets/#{tweet1.id}/retweets", params: valid_params, headers: { "Content-Type": 'Application/json' } }
      
      it 'should successful attach image to retweet' do
        retweet = tweet1.retweets.find(json_response['id'])
        expect(retweet.media).to be_attached
      end

      it 'should return created retweet' do
        expect(json_response['content']).to eq(valid_params[:content])
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end
    end
```


## Reply
## Likes, Bookmark