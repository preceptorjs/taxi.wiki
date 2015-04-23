#Chaining Interface - Getting Started

##Installation

You can install Taxi with the following command:
```shell
npm install taxi
```

This will install Taxi into the sub-folder ```node_modules``` in your current working directory. However, it will not remember later on that you installed it. Use this command only for trying it out. If you want to save it to your project that has a ```package.son```, then execute the following command to update the ```package.json``` to make it -remember- this module.

To add the module to your ```package.json``` dev-dependencies:
```shell
npm install --save-dev taxi
```
This will add Taxi to the development dependencies and will not be installed when the code is released to production - it is only there in developer mode.

##Overview

Taxi generally has two interfaces:
* Object-oriented programming interface - Every item will be treaded as its own object.
* Chaining interface - Every action has its own function that can be executed.

In this documentation, we will focus on the Chaining interface as this one is the most useful for quick and easy implementations. The object-oriented interface is more for bigger projects that will have a greater amount of maintaining.

The chaining interface functions are grouped into three categories:
* Element - Functions that retrieves information or act on single DOM elements
* Active-Window - Functions that retrieves information or act on the window itself
* Others - Functions that interact with the driver or the browser, but not with the active window or any DOM element.

##Synchronous & Asynchronous
In addition to having two interfaces, Taxi does also support two different types of instruction processing:
* Synchronous - Requests to the browser are blocking, and the "code" is waiting for a response. This will make your test code a lot easier to read, write, and maintain.
* Asynchronous - The traditional in JavaScript to execute requests. Requests are sent to the browser, and will return at any later point. Taxi uses Promises to handle the asynchronicity to avoid callback-hell.

In the rest of the documentation, we will concentrate on the synchronous mode since it is easier to read and understand. However, the code can easily be converted into the asynchronous mode as long as you have a good understanding of Promises.

##Getting a Selenium server

To get started, we need to connect to a Selenium server. This could be locally or somewhere in the cloud using services such as SauceLabs or BrowserStack.

In the following sections, I will explain the setup of each of these services.

###Selenium stand-alone server
This is a server that can be run on you local machine and will then be accessible on port 4444. 
To run this server, you need to have the Java SDK installed. Go to the Sun homepage for Java and install it.

Now, we can get the Selenium server.

Go to the [Selenium website](http://www.seleniumhq.org/download/) and download the "Selenium server". Click on the link provided. There should be a link at "Download version x.x.x" where the "x"s are replaced with the most recent version. Download the jar file and execute it as follows:

```
java -jar selenium-server-standalone-x.x.x.jar
```
Again, the "x" should be replaced with the correct version.

Now, the Selenium should be available at port 4444. Try opening "[http://localhost:4444/wd/hub](http://localhost:4444/wd/hub)" in your browser, and you should see the Selenium server interface listing all active session. 

Congratulations! Selenium is up and running.

Now: The only thing left here is to install some browsers that Selenium can start. Selenium expects the browsers to be at a specific location on your hard-drive. If you installed the browser into a custom directory, then you need to supply this information to Selenium.

Connect to the Selenium server by supplying the URL and the browser you want to use:
```javascript
// Just import Taxi
var taxi = require('taxi'); 

// Url of the local Selenium server
var url = 'http://localhost:4444/wd/hub'

// Select a locally installed Firefox browser (install it if you don't have it yet)
var capabilities = { browserName:'firefox' };

// Run in Synchronous mode
var configuration = { mode: taxi.Driver.MODE_SYNC };

// Connect to the SauceLabs service to get a Selenium session with a browser
var driver = taxi(url, capabilities, configuration);
```

With the ```browserName``` as ```firefox```, Selenium will try to find the binary of the browser, starting it up in the WebDriver mode that makes it possible to remote-control the browser, and starts a session with it.

Now, you can use the ```driver``` to control the browser.

###SauceLabs

The probably easiest and most painless way of getting Selenium running is to use the services of SauceLabs. SauceLabs is a cloud service that supplies you with hundreds of different browsers on different operating systems. There is a free account which limit your usage, but it should be enough for testing purposes. You can still upgrade later to a paid account when you like the service.

To get started, go to the [SauceLabs website](https://saucelabs.com) and sign-up for an account. When you are logged in, you will see on the left side in the navigation bar (at the bottom) a text-box with an access-key. Copy this key and add it to the following url within the code:

```javascript
// Just import Taxi
var taxi = require('taxi'); 

// Replace <username> and <accessKey> with your username and copied access key respectively
var url = 'http://<username>:<accessKey>@ondemand.saucelabs.com/wd/hub'

// Select Chrome 41.0 on the Windows 8.1 platform
var capabilities = { browserName:'chrome', version:'41.0', platform:'Windows 8.1' };

// Run in Synchronous mode
var configuration = { mode: taxi.Driver.MODE_SYNC };

// Connect to the SauceLabs service to get a Selenium session with a browser
var driver = taxi(url, capabilities, configuration);
```

That's it! Now, you can use the ```driver``` to control the browser.

##Hello Browser

In the following code snippets, the setup for the driver is expected to be completed and available as described above. Choose whichever option you prefer.

### Example - What's your name?
Anyways, let's start with a simple example. Let's go to Yahoo and print out the title of the page:

```javascript
// the driver should be already available

driver.chain().navigateTo('http://www.yahoo.com).title(function (title) { console.log(title); }).end();
```

Yes, it is a quite long line. So, let's break them into one line for each interaction:

```javascript
// the driver should be already available

driver.chain()
      .navigateTo('http://www.yahoo.com)
      .title(function (title) { 
               console.log(title); 
             }
      )
      .end();
```

That looks much better. Ok, let's see what we have here:

* ```driver.chain()``` - This line requests from the driver the chain object that supplies the chain interface.
* ```navigateTo('http://www.yahoo.com') - Navigates the browser to Yahoo.
* ```title(function (title) {``` - The title-call will ask the browser what title it has. As soon as the browser returns this value, Taxi will execute the anonymous function, supplying the title as first parameter.
* ```console.log(title);``` - This line is unrelated to Taxi, but it will print out the value in the title variable which is the title of the browser.
* ```end();``` - When everything is said and done, then the browser needs to be closed. This is done by calling ```end()```.

Let's move on to a more complex example.

### Example - Can you tell me about...

Let's say we want to know a little bit more about, let's say, Lions. So, let's go to Yahoo and search for "Lion":

```javascript
// the driver should be already available

driver.chain()
      .navigateTo('http://www.yahoo.com)
      .elementType('.searchwrapper .input-wrapper input', 'lion')
      .elementClick('button.searchsubmit')
      .pause(5000)
      .end();
```

Some of the calls are familiar from the previous example, but there are new ones. Let's have a look at the new one's in turn:
* ```elementType('<css selector>', '<search term>')``` - ```elementType``` will ask the browser to find a specific DOM element and type in some text. In this example, we selected the search-box on the Yahoo page to search something, entering in this case "lion". With the chaining interface, Taxi only supports CSS selectors to select a specific DOM element. This is the selector-type that is less error prone and easy to learn, especially if you are already familiar with CSS styling of HTML.
* ```elementClick('<css selector>)``` - As you can see, there is a pattern to it. When you want to interact with a DOM element, you will use always functions that start with ```element``` and as first parameter will always be a CSS selector to identify the DOM element. The rest of the function name identifies the action. In this case, we search the "submit" button and click on it.
* ```pause - Pause? Why do we want to pause? If we wouldn't do it here, the browser would close without us seeing the result. Selenium is just that fast. Oh, and the first parameter is the tim in milliseconds to wait - will wait here 5 seconds.

### Example - What did you find?

Ok. Now, we reached the result page but we don't have and information yet. Let's do that now by printing out all of the result titles:

```javascript
// the driver should be already available

driver.chain()
      .navigateTo('http://www.yahoo.com)
      .elementType('.searchwrapper .input-wrapper input', 'lion')
      .elementClick('button.searchsubmit')
      // All the same as before

      .elementText('.searchCenterMiddle .title', function (title) {
          console.log(title);
      })

      .end();
```
Most of the code is copied from the example above. One line was added:

```elementText('<css selector>', function (title) {``` - Again, you might see a pattern emerge: Every time you ask the browser something, retrieving information from it - not telling it what to do, then it requires a callback function that will be supplied as the last parameter. The result will then be in the first parameter of the callback execution. 

Actually, you can always supply a callback function as last parameter. Whenever Taxi is done with something, it checks if there is a callback, and then it will call it.

### Example - I need more information!

Ok. So, the title of the results might not be as helpful. What about printing out also the short description? Let's do that:

```javascript
// the driver should be already available

driver.chain()
      .navigateTo('http://www.yahoo.com)
      .elementType('.searchwrapper .input-wrapper input', 'lion')
      .elementClick('button.searchsubmit')
      // All the same as before

      .elements('.searchCenterMiddle .compTitle', function (element) {

          console.log(element.getElement('.title').getText());

          if (element.hasElement('div span')) {
              console.log(element.getElement('div span').getText());
          }
      })

      .end();
```

Yeah. That's quite a bit more code. Again, let's go through it one-by-one:
* ```elements('<css selector>', function (element) {``` - This call will retrieve all elements with that CSS selector and supply the element object as parameter in the callback function. here, we move only shortly int the object-oriented interface since these are more advanced use-cases. You might wonder: why is it advanced? See, what we do here is get each search-result entry (not just the title - see the updated selector) and then select first the title of the result and then the short description of it. You wouldn't be able to do that with the chaining interface since it will always use the document root as the context for searching the items. However, in the object-oriented interface, one can drill-down from one DOM element to the next.
* ```element.getElement('<css selector>').getText()``` - As mentioned, this is part of the object-oriented interface since we got an element and interact with that object. So, what it does here is select another element (here the title) from the search-result entry as parent and then we get the text content.
* ```element.hasElement('<css selector>')``` - Again a OO interface call, figuring out if a DOM element exist from that context. There are some results which don't have text (image results for example).
* ```element.getElement('<css selector>').getText()``` - Same as above but for the short-description.

I hope this all makes now a lot more sense.

There is one more thing:
As mentioned, every ```element``` function call has the CSS selector as first parameter, and it will execute the callback as soon as the interaction took place. However, one important thing to note here is that the CSS selector could return multiple elements. What will happen then? Well, Taxi will execute the callback function for every found element. That is why the ```elements``` call worked on all the results, not just the first on the page.

And that concludes our journey with "Getting Started". Have a look at the Chaining API to learn about all the other functions that are available to interact with the browser.

Enjoy the ride!