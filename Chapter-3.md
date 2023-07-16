# Do More With Tweets

Our Twitter clone has very basic functionalities. We are going to add more in the likeness of the actual Twitter app-after all it is a clone :man_shrugging: 

## Re-Tweets, Quote Tweets and Replies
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

Run your tests once again and they should all pass.

Let's now look at replies.
A reply to a tweet is also a tweet. This means replies will have a similar relationship with a tweet as retweets. A tweet can can have many replies and reply will belong to a tweet. 

As usual, we begin with tests.
Add the following line in the test associations context in the `tweet_spec.rb` file.

```ruby
  it { should have_many(:replies).dependent(:destroy).class_name('Tweet').with_foreign_key('tweet_id') }
```

Then go ahead and declare the association in `tweet.rb`

```ruby
  has_many :replies,
           dependent: :destroy,
           class_name: 'Tweet',
           foreign_key: 'tweet_id'
```

Run your entire test suite to ensure nothing breaks so far.

Now, let's test this association manually in the rails console.

![Alt text](https://github.com/paayaw0/twitter_clone_api/blob/main/replies_to_tweet.png)

Oops! We have `tweet.replies` return retweets too. This obviously is not what we want. 
Why is this happening though? Did we not define the associations properly? Not quite. Even though you declared a `has_many` relationship between `tweet` and `replies`, you still have the same foreign key reference in the `Tweet` model. `ActiveRecord` would give you the handy `.replies` method to easily query for replies but the actual sql query fired still uses the same foreign key column `tweet_id`. And so both `tweet.retweets` and `tweet.replies` will return the same result.

How do we resolve this. A not so elegant solution is to add boolean columns `is_retweet`, `is_quote_tweet`, and `is_reply` to the `Tweet` model with each defaulting to `false`. Anytime we create a retweet, a quote tweet or reply , we set the respective column to true and then use that in a where clause to scope the association so that when you call for replies like this
```
 tweet.replies
```
you get replies.

Another way would have been to rename the foreign key columns to match each association. Here is what I mean. In the `Tweet` model you will have this instead.

```ruby
  has_many :retweets,
           dependent: :destroy,
           class_name: 'Tweet',
           foreign_key: 'retweet_id'

  has_many :replies,
           dependent: :destroy,
           class_name: 'Tweet',
           foreign_key: 'reply_id'
```
and then you would proceed to create the `retweet_id` and `reply_id` columns for the `Tweet` model.

Which option should we choose. I believe there is no "right" answer as both solutions will work. However I would prefer the later because of semantic reasons. That option still lets me keep the `tweet_id` column as my foreign key link to the parent tweet and that reads better for than say `reply_id` or `quote_tweet_id`. Also, I am not in the mood to write migrations to alter the schema at this point which will involve renaming the `tweet_id` foreign key column to `retweet_id`(I know, lazy me :disappointed: ). I'll prefer to add the 3 extra boolean columns `is_retweet`, `is_quote_tweet` and `is_reply` and work with those instead to differentiate between the 3. So let's do that.

First we write a migration to add the 3 boolean columns

```ruby
class AddBooleanColumnsToTweets < ActiveRecord::Migration[7.0]
  def change
    add_column :tweets, :is_retweet, :boolean, default: false
    add_column :tweets, :is_quote_tweet, :boolean, default: false
    add_column :tweets, :is_reply, :boolean, default: false
  end
end
```

Run the migration to add these columns to the `tweets` table. Then in your `Tweet` model update your association declarations like so:

```ruby
  has_many :retweets, -> { where is_retweet: true },
           dependent: :destroy,
           class_name: 'Tweet',
           foreign_key: 'tweet_id'

  has_many :replies, -> { where is_reply: true },
           dependent: :destroy,
           class_name: 'Tweet',
           foreign_key: 'tweet_id'
```


Now in your rails console you can manually create a retweet, or a reply. When you now fetch retweets or replies to a tweet, you will see the correct set of tweets with the appropriate boolean column set to true will be returned. This is good.

We now return to our `TweetsController` and make a few changes. Looking at what we have now, the `/tweets/:id/retweets` handles both the creation of quote tweets and retweets. The idea behind this decision was that both are technically retweets so it made sense to lump them under one endpoint and determine the difference between them using what was passed in the params. That is, a quote tweet is created if the retweet has either content or media or both. A retweet has neither. 
The change we will need to make hear is with the method called on tweet object. Right now, `tweet.retweets.create(params) will create a retweet object, no more matter the params passed in. This means that even if `is_reply: true` is in the params at the time we make the post request, both `is_reply` column and `is_retweet` column will be set to `true`. This is not what we want. 
A way around this would be to add logic in the retweet endpoint to determine what method to call on tweet object depending on what params is passed in. Something like so:

```ruby
  def retweet
    @retweet =
      @tweet.retweets.create!(tweet_params) if tweet_params[:is_retweet]
      @tweet.replies.create!(tweet_params) if tweet_params[:is_quote_tweet]
      
    json_response(@retweet, :created)
  rescue ActiveRecord::RecordInvalid => e
    json_response({ message: e.message }, :unprocessable_entity)
  end
```

Kind of ugly isn't it?

A cleaner approach will be to create separate endpoints for each type of tweet. That is, `/tweets/:id/quote_tweets` for a `QuoteTweet`, `/tweets/:id/replies` for a `Reply` and we will leave `/tweets/:id/retweets` as it is to handle only retweets. But before we do that, let's declare the association between a tweet and a quote tweet. So in our `tweet_spec.rb` copy this code

```ruby
  it { should have_many(:retweets).conditions(is_quote_tweet: true).dependent(:destroy).class_name('Tweet').with_foreign_key('tweet_id') }
``` 

And now in the `Tweet` model copy this code

```ruby
  has_many :quote_tweets, -> { where is_quote_tweet: true },
           dependent: :destroy,
           class_name: 'Tweet',
           foreign_key: 'tweet_id'
```


In your `requests/tweets_spec.rb` file put in the following code snippet

```ruby
  describe 'POST #quote_tweet' do
    context 'Quote tweet with some content' do
      valid_params = { content: 'I want to explore the internals of Ruby' }

      before do
        post "/tweets/#{tweet1.id}/quote_tweets", params: valid_params.to_json,
                                              headers: { "Content-Type": 'Application/json' }
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end

      it 'should return created quote tweet' do
        expect(json_response['content']).to eq(valid_params[:content])
      end
    end

    context 'Quote tweet with just media' do
      let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
      let!(:valid_params) { { media: image_file } }

      before do
        post "/tweets/#{tweet1.id}/quote_tweets", params: valid_params, headers: { "Content-Type": 'Application/json' }
      end

      it 'should successful attach image to quote tweet' do
        retweet = tweet1.quote_tweets.find(json_response['id'])
        expect(retweet.media).to be_attached
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end
    end

    context 'Quote tweet with both content and media' do
      let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
      let!(:valid_params) do
        {
          media: image_file,
          content: 'I want to explore the internals of Ruby'
        }
      end

      before do
        post "/tweets/#{tweet1.id}/quote_tweets", params: valid_params, headers: { "Content-Type": 'Application/json' }
      end

      it 'should successful attach image to quote tweet' do
        retweet = tweet1.quote_tweets.find(json_response['id'])
        expect(retweet.media).to be_attached
      end

      it 'should return created quote tweet' do
        expect(json_response['content']).to eq(valid_params[:content])
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end
    end
  end

  describe 'POST #reply_tweet' do
    context 'Reply tweet with some content' do
      valid_params = { content: 'I want to explore the internals of Ruby' }

      before do
        post "/tweets/#{tweet1.id}/replies", params: valid_params.to_json,
                                              headers: { "Content-Type": 'Application/json' }
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end

      it 'should return created reply to tweet' do
        expect(json_response['content']).to eq(valid_params[:content])
      end
    end

    context 'Reply tweet with just media' do
      let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
      let!(:valid_params) { { media: image_file } }

      before do
        post "/tweets/#{tweet1.id}/replies", params: valid_params, headers: { "Content-Type": 'Application/json' }
      end

      it 'should successful attach image to reply a tweet' do
        retweet = tweet1.replies.find(json_response['id'])
        expect(retweet.media).to be_attached
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end
    end

    context 'Reply tweet with both content and media' do
      let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
      let!(:valid_params) do
        {
          media: image_file,
          content: 'I want to explore the internals of Ruby'
        }
      end

      before do
        post "/tweets/#{tweet1.id}/replies", params: valid_params, headers: { "Content-Type": 'Application/json' }
      end

      it 'should successful attach image to reply a tweet' do
        retweet = tweet1.replies.find(json_response['id'])
        expect(retweet.media).to be_attached
      end

      it 'should return created reply to a tweet' do
        expect(json_response['content']).to eq(valid_params[:content])
      end

      it 'should return 201 status for code' do
        expect(response).to have_http_status(201)
      end
    end
  end
```

Then in your `config/routes.rb` file define the endpoint to quote a tweet.

```ruby
  post "/tweets/:id/quote_tweets", to: "tweets#quote_tweet", as: :quote_tweets
  post "/tweets/:id/replies", to: "tweets#reply_tweet", as: :replies
end
```

Now in your `tweets_controller.rb` define both the `quote_tweet` and `reply_tweet` methods with appropriate logic

```ruby
  def quote_tweet
    @retweet = @tweet.quote_tweets.create!(tweet_params)
    json_response(@retweet, :created)
  rescue ActiveRecord::RecordInvalid => e
    json_response({ message: e.message }, :unprocessable_entity)
  end

  def reply_tweet
    @retweet = @tweet.replies.create!(tweet_params)
    json_response(@retweet, :created)
  rescue ActiveRecord::RecordInvalid => e
    json_response({ message: e.message }, :unprocessable_entity)
  end
```

Don't forget to set up a tweet for these methods in the `before_action` filter. It should look like this

```ruby
  before_action :set_tweet, only: %i[show update destroy retweet quote_tweet reply_tweet]
```
## Likes, Bookmark