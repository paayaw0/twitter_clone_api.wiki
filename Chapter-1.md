## Testing File Attachments

The previous chapter set the ball rolling with the ability to perform CRUD actions on a tweet. However, even though it is possible to create a tweet with some media type, we don't have the functionality covered in our tests. This chapter will address that. We will also use this chapter to introduce a very handy tool you will need in API development and testing called Postman. Postman is a REST Client that allows you to effectively build, interact with and test your APIs.

## Media Upload with Active Storage
Our twitter_clone api in addition to creating a tweet with text content also allows for uploading media which could be in any form(image, gifs, video,etc). This would be a nice thing to have. However, in as much as we want our users to freely express themselves using non-textual media, we need to place some restrictions on the size of images, length of video uploaded, etc.

But before we add these validations/restrictions, we must include media upload to our current tests. 
We will begin with our `Tweet` model. We will first re-write the spec testing the valid tweets to include tweets with only media attached.


```ruby
context 'should be valid with either attributes present' do
  it 'when only content is present' do
    tweet.content = 'some content'
    expect(tweet).to be_valid
  end

  it 'when only media is uploaded' do
    path = File.open(Rails.root.join('sample_media', 'sample_image.jpg'))
    image = fixture_file_upload(path, 'image/jpeg')
    tweet.media.attach(image)
    tweet.save

    expect(tweet).to be_valid
  end
end
```

We will also go ahead and write tests to validate which media types our app will support. For now, just to keep it simple, we will allow users to upload only images. I have gone ahead and created a directory in the root of the application called [sample_media](https://github.com/paayaw0/twitter_clone_api/tree/main/sample_media) with a sample of files of various mime types. We will use these to tests how our app supports the specific types.

Let's write spec to test this. 


```ruby
context 'media type validation' do
    context 'no support for' do
      let(:path) { File.open(Rails.root.join('sample_media', 'sample_csv.csv')) }
      let(:csv) { fixture_file_upload(path, 'text/csv') }

      before { tweet.media.attach(csv) }

      it 'csv files' do
        tweet.save

        expect(tweet).to_not be_valid
      end

      it 'raise error' do
        expect { tweet.save! }.to raise_error(ActiveRecord::RecordInvalid)
      end

      it 'tweet object should have error message' do
        tweet.save
        expect(tweet.errors.messages[:media].first).to eq 'is not a supported media type'
      end
    end

    context 'support for' do
      let(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
      let(:image) { fixture_file_upload(path, 'image/jpeg') }

      it 'image files' do
        tweet.media.attach(image)
        tweet.save

        expect(tweet).to be_valid
      end
    end
  end
```

If you run the specs you will see that it fails for one of the scenarios. Let's fix that.

We can go into our `tweet.rb` and write the validation logic for the media attribute. But we can also do that by creating another custom validator. The advantage here is we can put very complex logic around our validation in our custom validation classes and only write simple active record validations in the model. This will prevent your model class from bloating with code that could otherwise be abstracted away.

Since we are validating a specific attribute, that is, media attribute, we need a special kind of validator class that will inherit from `ActiveModel::EachValidator`. This will allow us to validate individual attributes.

So let's create `MediaSupportValidator` class and write the following code:

```ruby
class MediaSupportValidator < ActiveModel::EachValidator
  SUPPORTED_MEDIA = ['image/jpg', 'image/png', 'image/jpeg']

  def validate_each(tweet, attribute, value)
    return if SUPPORTED_MEDIA.include?(value.attachment.blob.content_type)

    tweet.errors.add(attribute, 'is not a supported media type')
  end
end
```

Now, in our `tweet.rb` file, we can add this line to make use of our new custom validator

```ruby
validates :media, allow_blank: true, media_support: true
```
Note that the `allow_blank` options is set to true to allow for the tweet not have this attribute present. The other option, `media_support: true` tells active record to use the `MediaSupportValidator` class. Your `Tweet` model should now look like this.

```ruby
class Tweet < ApplicationRecord
  include ActiveModel::Validations

  has_one_attached :media

  validates_with TweetValidator
  validates :media, allow_blank: true, media_support: true
end
```
Now, we can run our tests and see that they all pass.

![](https://github.com/paayaw0/twitter_clone_api/blob/main/media_validation.png)

Now we have a simple validation for supported media type at the model level. We will surely come back and extend the validation to include restrictions on image size, support for extra mime types and their respective validations(eg, video or audio length/size, much much later on)

Let's now go into our request specs and add scenarios where media is attached.
We will write a new set of scenarios testing how the application supports various mime types.  For now, we just support images.
Put the code below in the block that tests the POST action

```ruby
    context 'when image is uploaded' do
      context 'is supported' do
        let!(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
        let!(:image_file) { fixture_file_upload(path, 'image/jpeg') }
        let!(:valid_params) { { media: image_file } }

        before { post '/tweets', params: valid_params, headers: { "Content-Type": 'Application/json' } }

        it 'should successful attach image to tweet object' do
          tweet = Tweet.find(json_response['id'])
          expect(tweet.media).to be_attached
        end

        it 'should return 201 status for code' do
          expect(response).to have_http_status(201)
        end
      end

      context 'is not supported' do
        let!(:path) { File.open(Rails.root.join('sample_media', 'sample_csv.csv')) }
        let!(:csv_file) { fixture_file_upload(path, 'text/csv') }
        let!(:valid_params) { { media: csv_file } }

        before { post '/tweets', params: valid_params, headers: { "Content-Type": 'Application/json' } }

        it 'should not attach image to tweet object' do
          expect(json_response['message']).to eq('Validation failed: Media is not a supported media type')
        end

        it 'should return status code of unprocessable_entity' do
          expect(response).to have_http_status(422)
        end
      end
    end
```

When you run the entire test suite, everything should pass. We now are sure that users can create a valid tweet and when the tweet has a media attached, it is of image type.

## Manual Testing with Postman REST Client
Postman is a platform that allows developers to design, build and test their APIs. It is one of the popular tools out there for interacting with and testing APIs. We would use this tool through out this tutorial. So if you don't have it on your system you can visit [this link](https://learning.postman.com/docs/getting-started/installation-and-updates/) to download and install it on your system. After you have successfully installed it on your system, visit [this link](https://learning.postman.com/docs/getting-started/sending-the-first-request/) to learn how to interact with an API. 

### Interacting with our Twitter Clone API Using Postman

Now that you know how to send requests using POSTMAN, let's try it out with our Twitter Clone API. First, in your terminal run the code below to start your Rails server.

```
rails server
```
Then in Postman, put the following request url in

![get request](https://github.com/paayaw0/twitter_clone_api/blob/main/first_get_request.png)

As you can see there is only the empty array returned in the response body. Also on the far right is the status of the response body, which is the expected **200 OK** status code. This means our request was successful, we just don't have any tweets. So let's manually create one using Postman.

First type in 

```
localhost:3000/tweets
```

in Postman and change the request type to **POST** as shown below and click send.

![post request](https://github.com/paayaw0/twitter_clone_api/blob/main/post_request.png)

As you can see we have something returned and it's a validation error message telling us that our tweet can't be blank. Our validation is working. 

Let's create a valid tweet. We will create another post request and copy the following code in the body

```
 {
    "content": "My first tweet"
 }
```

![post request](https://github.com/paayaw0/twitter_clone_api/blob/main/second_post_request.png)

As you can see we have something in our response which is our first tweet, with the status code of **201 Created**

Now we can interact with our API knowing that it will give us the expected responses. Go ahead and try to **fetch** a tweet, **update** a tweet, and **delete** a tweet. You should come something similar to the screen shots below.

fetch a tweet
![fetch a tweet](https://github.com/paayaw0/twitter_clone_api/blob/main/fetch_a_tweet.png)

update a tweet
![update a tweet](https://github.com/paayaw0/twitter_clone_api/blob/main/update_a_tweet.png)

delete a tweet
![delete tweet](https://github.com/paayaw0/twitter_clone_api/blob/main/delete_a_tweet.png)

post with supported media
![post with supported media](https://github.com/paayaw0/twitter_clone_api/blob/main/post_with_supported_media.png)

post with unsupported media
![post with unsupported media](https://github.com/paayaw0/twitter_clone_api/blob/main/post_with_unsupported_media.png)

Nice!!!

There is certainly a lot more you can do with **Postman** so I suggest you read more on its usage.
 
## Extend validations: restrict size of images, as well as amount of characters in content of tweet

We need to extend our validation on tweets to include restricting image sizes and length of texts. 
Let's start with placing a limit on length of text. We will like to place a limit of 140 characters per tweet. We can specify this limit easily in our model with the `length` helper method active record gives us. This validation doesn't have any complex logic so it's fine to put it in your `Tweet` model.

We will first write a test case against this. So in your `spec/models/tweet_spec.rb` copy the following code:

```ruby
context 'character limit to content' do
    before do
      tweet.content = 'But I must explain to you how all this mistaken idea of denouncing pleasure
      and praising pain was born and I will give you a complete account of the system, and 
      expound the actual teachings of the great explorer of the truth, the master-builder of human happiness. 
      No one rejects, dislikes, or avoids pleasure itself, because it is pleasure, but because those who do not 
      know how to pursue pleasure rationally encounter consequences that are extremely painful. Nor again is there 
      anyone who loves or pursues or desires to obtain pain of itself, because it is pain, but because occasionally 
      circumstances occur in which toil and pain can procure him some great pleasure. To take a trivial example, which 
      of us ever undertakes laborious physical exercise, except to obtain some advantage from it? But who has any right 
      to find fault with a man who chooses to enjoy a pleasure that has no annoying consequences, or one who avoids a pain 
      that produces no resultant pleasure?'
    end

    it 'raise error when limit is exceeded' do
      expect{ tweet.save! }.to raise_error(ActiveRecord::RecordInvalid)
    end

    it 'tweet object should have error message' do
      tweet.save
      expect(tweet.errors.messages[:content].first).to eq('character limit of 140 execeeded!')
    end
  end
```

Now, let's write our validation in our `Tweet` model. 

```ruby
validates :content, allow_blank: true, length: { maximum: 140, message: 'character limit of 140 exceeded!' }
```

Now run your tests. They should pass.

```
rspec spec/models/tweets_spec.rb
```

Alright. We finally write validation to limit the size of images uploaded. We should permit images as long as they are of size 2MB or less. 
In our `spec/models/tweets_spec.rb` write the following:

```ruby
context '2MB size limit on images' do
    let(:path) { File.open(Rails.root.join('sample_media', 'sample_image.jpg')) }
    let(:image) { fixture_file_upload(path, 'image/jpeg') }

    before { tweet.media.attach(image) }

    it 'raises error when size limit is exceeded' do
      expect{ tweet.save! }.to raise_error(ActiveRecord::RecordInvalid)
    end

    it 'tweet object should have error message' do
      tweet.save
      expect(tweet.errors.messages[:media].first).to eq('image size exceeds the 2MB limit!')
    end
  end
```
Then let's create another custom validator class called `MediaValidator` and add this code to it

```ruby
class MediaValidator < ActiveModel::EachValidator
  def validate_each(tweet, attribute, value)
    return unless value.attachment.blob.byte_size > 2.megabytes

    tweet.errors.add attribute, 'image size exceeds the 2MB limit!'
  end
end
```

In your `Tweet` model, add `media: true` as an extra argument to instruct active record to use our newly created custom validation

```ruby
validates :media, allow_blank: true, media_support: true, media: true
```

Now run your entire test suite and nothing should break. 

Let's move on to the [next chapter](https://github.com/paayaw0/twitter_clone_api/wiki/Chapter-3).
