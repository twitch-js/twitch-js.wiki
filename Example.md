# Use

## NodeJS

### Setting up

1. Add TwitchJS to your projet
```bash
npm install --save twitch-js
```

2. Import TwitchJS
```js
// ES2015 syntax
import Twitch from 'twitch-js';

// OR ES5 syntax
const TwitchJS = require('twitch-js');
```

### Configuration
1. Setup the client with your configuration (more details [here](https://github.com/marcandrews/twitch-js/wiki/Configuration)) :
```js
var options = {
  channels: ["#isak_"],
  identity: {
    username: "Isak_",
    password: "oauth:a29b68aede41e25179a66c5978b21437"
  }
}

var client = new TwitchJS.client(options);
client.connect();
```

### Use it
```js
client.on('chat', function(channel, userstate, message, self) {
  if(self) return;

  if(message === '!command') {
    client.say(channel, 'Hello world !');
  }
});
```

# Useful function

## Parsing messages and emotes

_Thanks [@AlcaDesign](https://github.com/AlcaDesign) for this function, [more info here](https://github.com/tmijs/tmi.js/issues/11#issuecomment-116459845)._

```js
function formatEmotes(text, emotes) {
        var splitText = text.split('');
        for(var i in emotes) {
            var e = emotes[i];
            for(var j in e) {
                var mote = e[j];
                if(typeof mote == 'string') {
                    mote = mote.split('-');
                    mote = [parseInt(mote[0]), parseInt(mote[1])];
                    var length =  mote[1] - mote[0],
                        empty = Array.apply(null, new Array(length + 1)).map(function() { return '' });
                    splitText = splitText.slice(0, mote[0]).concat(empty).concat(splitText.slice(mote[1] + 1, splitText.length));
                    splitText.splice(mote[0], 1, '<img class="emoticon" src="http://static-cdn.jtvnw.net/emoticons/v1/' + i + '/3.0">');
                }
            }
        }
        return splitText.join('');
    }
```

Example : 
```js
var message = 'OpieOP haha Kappa lel',
    emotes = {356:['0-5'],25:['12-16']};
    messageWithEmotes = formatEmotes(message, emotes);
```