## Table of contents
* [Is AI dangerous?](#ai_danger)
* [What is AI?](#ai_what)
* [Tests](#tests)
* [Bias](#bias)
* [Fun](#fun)

<a name="ai_danger"></a>
### Is AI dangerous?

Will AI rule the world? Will robots kill us?<br>
On the one hand we remember sweet (at that time) Haley Joel Osment as David in _Artificial Inteligence: AI_ movie, but on the other hand, we watch Elon Musk warning us against power of AI.<br>
Let's delve into this topic and find out what we should be aware of, scare of, hope of.

<a name="ai_what"></a>
### What is AI

In a nutshell, it's David.<br>
It is able to reason, discover meaning, generalize, learn from past experience, use language, recall from memory.<br>
It is creative, can manipulate, has perception and social intelligence.<br>
I say, robotic human.<br>
Lots, huh?<br>

It's because we call it __strong AI__ (__AGI__ - _Artificial General Intelligence_).<br>
We are quite far away from achieving this so far.<br>

So... where we are?<br>
It's called __weak AI__*, which means pattern matching and focused on narrow tasks.<br>

How do we know that something is AI?<br>
There are three basic tests to check it.<br>

### Tests

The old one, from 1936, called __Turing Test__.<br>
Evaluator asks open-ended questions of the human and machine.<br>
If the evaluator can't determined which one is human, then it is presumed that machine is intelligent.<br>

__Kurzweil-Kapor Test__ is similar but more demanding.<br>
In this case machine is supposed to have a conversation for two hours.<br>
When a 2 of 3 judges believe it is human, than it wins.<br>

Steve Wozniak proposed another test, called __Coffee Test__.<br>
To pass it, robot has to go to the stranger's house, locate kitchen and prepare coffee.<br>
Easy.<br>

### Bias

Before, our AI brings us a cup of coffee in the morning, we need to feed it first.<br>
Feed with data.<br>
AI is not a chihuahua of course, our system needs appropriate amount of data, mean person would say that more than .xls file can contain.<br>
In the next step we take care about quality of our data, which basically means clean raw data (unify it) and to label it.<br>
Both tasks are complex and if we make a small mistake here our data is useless, which means waste of money.<br>
If we talk about money, one of the danger of AI is that only the richest ones can afford it. In consequences difference between rich and poor will grow until it is not possible to close a gap.<br>
Moreover, we suffer from lack of transparency, still more data standards and regulations are needed.<br>

OK, so done. We collect and prepare data, wait week for our algorithm to finish and voila! we can finally create beautiful report with graphs based on it.<br>
Hold on.<br>
Check if there wasn't any bias in your data.<br>
What kind of, you ask.<br>

Starting from collecting the data.<br>
Check if your data represents reality. Most common example is face recognition programm.<br>
While downloading pictures from eg. ImageNet, you need to remember that 45% are from USA (light-skinned faces) and 13% are from China and India, which constitute 36% of population.<br>
Consequences?<br>
Your program will have problems with recognizing dark-skinned faces or just like in case of camera program that notify user when photographed person is blinking it will constantly blinks when you try to make a photo of your 
Asian friend.<br>

Then check if your data isn't reflecting existing prejudices.<br>
If you take historical data regarding employment, you can be sure that you AI system will learn to favorite men over women.<br>
To cure this problem, just use weights to decrease disproportions between men and women.<br>

Another bias is a goal conflict.<br>
It's not only the case that our AI will use all resources on Earth to produce stamps for us (see video in presentation), but it can be related to eg. gender bias.<br>

AI works for rewards and this lead to echo chamber effect.<br>
It may happen that you will be locked in informational bubble. AI will send you more information that is coincident with your beliefs and interests.<br>
Seems to be desirable? Isn't it what I paid for?<br>
Not, it's not.<br>
We need information with opposite opinion to ours, to think, to broaden our minds.<br>

Unfortunately, it is hard to fix those biases.<br>
Why? Because, we need to see them first and they are usually not so evident.<br>
Therefore, we need to pay more attention during process of preparing the data, choosing attributes, etc.<br>
Moreover, we need to have in mind that Deep Learning is tested for performance and is not designed with bias detection in mind.<br>

To sum up, bias comes from the people not from algorithms.<br>
AI will continue the patterns you show it.<br>
Remember Tay from Microsoft? Internet is full of trolls...<br>


*Google Deep Mind (that one that creates AlphaGo that beat Lee Se-dol in Go) is mentioned as an example of AGI.

[Presentation](https://slides.com/lisieslajdy/ai_limitations)

---

#### Fun

Match AI system with corresponding bias:<br>
![Bias match game](https://github.com/NataliaLis/extras/blob/master/pictures/Bias_game.png)