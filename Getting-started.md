_Learn how to start building software on the fly with **RAMA**os._

# **Introduction to RAMAos**

RAMAos is a cloud-based platform where you can work on your code live. That means that any changes to the code will update seemlessly between devices in real time. RAMAos is the first product of the RAMA family. The main vision of RAMAos is to allow every user to access to the code behind the software they are using, and modify it to their benefit, much like open source software. The core difference between RAMAos and other open source is its ability to provide a cloud-based web platform that is ready and optimized for collaborative work and seamless multidevice handling from the get go.

# What is RAMAscript?
RAMAscript is the user-tier programming language used in RAMAos. Built from a javascript foundation, it inherently integrates and is fully compatible with existing programming languages.

# Where do I start?
You do not need to sign up to start working on RAMAos. Create your first, unique instance of RAMAos by visiting the following link: [ramaos.com](http://ramaos.com){:target="_blank"}

_Please keep in mind that any work you do is tied to the working URL. If the working URL is not bookmarked and is lost, your RAMAos instance will be gone forever! Creating an account and logging in automatically takes care of saving your URLs for you, so you never accidentally lose access to your work on RAMAos._

# RAMAcode and Live view
When you first visit [ramaos.com](http://ramaos.com/), you'll see the template for a sample app created with RAMAscript. This sample app is a message board, which we will be using as a tutorial to get acquainted with the basic functions of RAMAscript.

The **RAMA**os dashboard shows two panels: RAMAcode (left) and Live View (right). Anything changed in RAMAcode reflects on the Live View in real time, across all devices sharing the same working URL. To test this, find the value for **background** in the fourth line of RAMAcode and change it from **#FFC94A** to **#808080**. The Live View background color should immediately change to gray without the need to refresh your browser. Note that RAMAos interprets every key stroke as you type. The flashing red color you see while you are typing means that the line of code is not valid until you finish typing it and **RAMA**os can interpret it correctly. Feel free to tinker with other values in RAMAcode and see how any changes you make to the code instantly reflect on the Live View.

# **RAMA**script

Let's take a closer look at RAMAcode, line by line, so you can get acquainted with the basics of RAMAscript.

If you are familiar with web development, you'll immediately recognize the first line in RAMAcode as a comment. Just like in most other programming languages, RAMAscript will treat any line of code starting with **//** as a comment that does not affect the functionality of said code. It is merely an indicator for the developer and whomever reads the code. In this case, it's the title of the app.

Following the first comment is a declaration. In RAMAscript, declarations are chunks of code where you declare variables