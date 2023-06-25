## Testing File Attachments

The previous chapter set the ball rolling with the ability to perform CRUD actions on a tweet. However, even though it is possible to create a tweet with some media type, we don't have the functionality covered in our tests. This chapter will address that. We will also use this chapter to introduce a very handy tool you will need in API development and testing. Postman API is REST Client that allows you to effectively build and test your APIs.

## Media Upload with Active Storage
Our twitter_clone api in addition to creating a tweet with text content also allows for uploading media which could be in any form(image, gifs, video,etc). This would be a nice thing to have. However, in as much as we want our users to freely express themselves using non-textual media, we need to place some restrictions on the size of images, length of video uploaded, etc.

But before we add these validations/restrictions, we must include media upload to our current tests. 
We will begin with our model. We will first re-write the spec testing the valid tweets to include tweets with only media attached.


```ruby
context 'should be valid with either attributes present' do
      it 'when only content is present' do
        tweet.content = 'some content'
        expect(tweet).to be_valid
      end

      it 'when only media is uploaded' do
        path = File.open(Rails.root.join('sample_media', 'eye.jpg'))
        image = fixture_file_upload(path, 'image/jpeg')
        tweet.media.attach(image)
        tweet.save

        expect(tweet).to be_valid
      end
    end
```