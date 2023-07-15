# Do More With Tweets

Our Twitter clone has very basic functionalities. We are going to add more in the likeness of the actual Twitter app-after all it is a clone :man_shrugging: 

## Re-Tweet
In [chapter 1](https://github.com/paayaw0/twitter_clone_api/wiki/Chapter-1#summary-of-data-modeling) we established the relationship a re-tweet has with a tweet and a user. A tweet can have many retweets but scoped one per user, and a retweet belongs to both a tweet and a user. We have built out the user model yet so we will just focus on tweets for now.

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

Now that we can manually create retweets, let's create an endpoint to give users this capability.

As usual, we write tests for this.



## Reply
## Quote
## Likes, Bookmark