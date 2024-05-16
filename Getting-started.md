_Learn how to start building software on the fly with **RAMA**os._

# **Introduction to RAMAos**

**RAMA**os is a cloud-based platform where you can work on your code live. That means that any changes to the code will update seemlessly between devices in real time. The vision of **RAMA**os is to allow every user to access to the code behind the software they are using, and modify it to their benefit, much like open source software. The core difference between **RAMA**os and other open source software is its ability to provide a cloud-based web platform that is ready and optimized for collaborative work and seamless multidevice handling from the get go.

# What is RAMAscript?
**RAMA**script is the user-tier programming language used in **RAMA**os and all **RAMA** products. Built from a javascript foundation, it inherently integrates and is fully compatible with existing programming languages. **RAMA**script allows efficient coding with the minimum amount of characters necessary (in comparison with existing programming languages), which produces software that is optimized by default. 

# Where do I start?
You do not need to sign up to start working on **RAMA**os. Create your first, unique instance of **RAMA**os by visiting the following link: [ramaos.com](http://ramaos.com){:target="_blank"}

If you look at the URL on your browser, you'll notice that query parameters were automatically appended after the root URL (ramaos.com). This new URL is your working URL, which is used to share and sync your **RAMA**os instance across devices.

_Please keep in mind that any work you do is tied to the working URL. If the working URL is not bookmarked and is lost, your **RAMA**os instance will be gone forever! Creating an account and logging in automatically takes care of saving your URLs for you, so you never accidentally lose access to your work on **RAMA**os._

# RAMAcode and Live view
When you first visit [ramaos.com](http://ramaos.com/), you'll see the template for a sample app created with **RAMA**script. This sample app is a message board, which we will be using as a tutorial to introduce the basic functions of **RAMA**script.

The **RAMA**os dashboard shows two panels: **RAMA**code (left) and Live View (right). Anything changed in **RAMA**code reflects on the Live View in real time, across all devices sharing the same working URL. To test this, find the value for **background** in the fourth line of **RAMA**code and change it from **#FFC94A** to **#808080**. The Live View background color should immediately change to gray without the need to refresh your browser.

Now, copy your working URL and paste it on another device's browser. Notice how the background is also gray on every new device where you open the working URL. Feel free to tinker with other values in **RAMA**code on any of the devices where you copied your working URL. You'll be able to see your changes happening in real time across all of them!

_Note that **RAMA**os parses every key stroke as you type. The flashing red color you see while you are typing means that the line of code is not valid. It will remain red until you finish typing a valid line of code and **RAMA**os can parse it correctly._

# **RAMA**script

Let's take a closer look at **RAMA**code, line by line, so you can get acquainted with the basics of **RAMA**script.

If you are familiar with web development, you'll immediately recognize the first line in **RAMA**code as a comment. Just like in many other programming languages, **RAMA**script will treat any line of code starting with **//** as a comment that does not affect the functionality of the code. Comments are a place for developers to insert information about how specific parts of the code work.

Following the first comment is a declaration. In **RAMA**script, declarations are chunks of code where you define the labels you'll be using to handle data and parameters. Notice the second line is indented. RAMA**script** uses indentation for grouping statements.