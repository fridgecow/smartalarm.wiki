## Events Produced
- **smartalarm_awake** - when Smart Alarm detects you're awake. This will also trigger during light sleep - maybe set up a timer rule in whatever you trigger!
- **smartalarm_asleep** - when Smart Alarm detects you've fallen asleep
- **smartalarm_alarm** - when the alarm goes off
- **smartalarm_tracking** - when Sleep Tracking is started

(awake and asleep events use the same algorithm as sleep analysis to detect sleep, as of v1.6.2a)
## How to use
Assuming you have some knowledge of IFTTT, you need to:
1. Go [here](https://ifttt.com/maker_webhooks), click on "Documentation" and input "Your key" into the Smart Alarm preferences on your watch. Yes, this is a huge pain.
2. Go [here](https://ifttt.com/create/if-receive-a-web-request?sid=2) to create a new IFTTT webhook trigger. Choose one of the "event names" listed above.
3. Pick your action! Great examples are smart bulbs (e.g Hue) & Spotify