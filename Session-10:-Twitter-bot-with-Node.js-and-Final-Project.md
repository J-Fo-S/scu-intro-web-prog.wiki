Hi All, our semester together is coming to a close. To end it well, we have one final tutorial and a final project. First the tutorial: we are going to see how surprisingly (and maybe frighteningly) easy it is to create a simple Twitter bot. You will need both a Twitter account and an Twitter API to do this. Please follow the instructions in this [tutorial](https://codeburst.io/build-a-simple-twitter-bot-with-node-js-in-just-38-lines-of-code-ed92db9eb078)

After this, we can make a simple addition to the code so we can enter search terms to our own program through the command line (like our own API). Basically, we want the program to only work if a user enters a search term, which could be anything. One thing to note, special characters must be enclosed with " ". In particular, this applies to the "#", if you wanted to search for a hashtag. For example, typing ```node app.js number 1``` will search for the term "number 1" with or without a hashtag. ```node app.js "#"number 1``` will search for the hash tag as well. We could make a workaround for this annoying feature, but it will make the code less clear at first.

Anyways, the final code for the ```app.js``` file then looks like this:

```
var Twitter = require('twitter');
var config = require('./config.js');
var T = new Twitter(config);

const q_search = process.argv.splice(2);
const q_string = q_search.join(' ');
console.log(q_string);

// Set up your search parameters
var params = {
  q: q_string,
  count: 10,
  result_type: 'recent',
  lang: 'en'
}

// Initiate your search using the above paramaters
T.get('search/tweets', params, function(err, data, response) {
  // If there is no error, proceed
  if(!err){
    // Loop through the returned tweets
    for(let i = 0; i < data.statuses.length; i++){
      // Get the tweet Id from the returned data
      let id = { id: data.statuses[i].id_str }
      // Try to Favorite the selected Tweet
      T.post('favorites/create', id, function(err, response){
        // If the favorite fails, log the error message
        if(err){
          console.log(err[0].message);
        }
        // If the favorite is successful, log the url of the tweet
        else{
          let username = response.user.screen_name;
          let tweetId = response.id_str;
          console.log('Favorited: ', `https://twitter.com/${username}/status/${tweetId}`)
        }
      });
    }
  } else {
    console.log(err);
  }
})
```

### Final Project

Your final project is to embed one of your p5.js programs into your website. This can be done fairly simply with an HTML element called ```<iframe>``` Unlike before, I am not going to show you how to do this in tutorial format. Rather, you can search and modify how someone else has done it (hint hint, I have done it). Your website then must have at least 4 pages:
1. Home page
2. Bio/About
3. CV/Portfolio
4. p5.js program

### Due Date: June 21st at 11:59 p.m. - Submit on the Course Home Page!
