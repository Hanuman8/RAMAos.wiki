_Learn how to start building software on the fly with **RAMAos**._

# **Introduction to RAMAos**

**RAMAos** is a cloud-based platform where you can work on your code live. That means that any changes to the code will update seemlessly between devices in real time. The aim of **RAMAos** is to allow every user to access to the code behind the software they are using, and modify it to their benefit. It provides an Integrated Development Environment that is ready and optimized for collaborative work and seamless multidevice handling from the get go.

# What is RAMAscript?
**RAMAscript** is the user-tier programming language used in **RAMAos** and all **RAMA** products. Built from a javascript foundation, it inherently integrates and is fully compatible with existing programming languages. **RAMAscript** allows efficient coding with the minimum amount of characters necessary (in comparison with existing programming languages), which produces software that is optimized by default. 

# Where do I start?
You do not need to sign up to start working on **RAMAos**. Create your first, unique instance of **RAMAos** by visiting the following link: [ramaos.com](http://ramaos.com).

If you look at the URL on your browser, you'll notice that query parameters were automatically appended after the root URL (ramaos.com). This new URL is your working URL, which is used to share and sync your **RAMAos** instance across devices.

_Please keep in mind that any work you do is tied to the working URL. If the working URL is not bookmarked and is lost, your **RAMAos** instance will be gone forever! Creating an account and logging in automatically takes care of saving your URLs for you, so you never accidentally lose access to your work on **RAMAos**._

# RAMAcode and Live view
When you first visit [ramaos.com](http://ramaos.com/), you'll see the template for a sample app created with **RAMAscript**. This sample app is a message board, which we will be using as a tutorial to introduce the basic functions of **RAMAscript**.

The **RAMAos** dashboard shows two panels: **RAMAcode** (left) and Live View (right). Anything changed in **RAMAcode** reflects on the Live View in real time, across all devices sharing the same working URL. To test this, find the value for **background** in the fourth line of **RAMAcode** and change it from **#FFC94A** to **#808080**. The Live View background color should immediately change to gray without the need to refresh your browser.

Now, copy your working URL and paste it on another device's browser. Notice how the background is also gray on every new device where you open the working URL. Feel free to tinker with other values in **RAMAcode** on any of the devices where you copied your working URL. You'll be able to see your changes happening in real time across all of them!

_Note that **RAMAos** parses every key stroke as you type. The red shade you see on **RAMAcode**'s background while you are typing indicates that the line of code is not valid. It will return to white once you finish typing a valid line of code and **RAMAos** can parse it correctly._

# **RAMAscript**

Let's take a closer look at **RAMAcode**, line by line, so you can get acquainted with the basics of **RAMAscript**. We will gloss over a few functions and their basic purpose. You can look up any function in the [Documentation](Documentation) for all the information on what it can do for you.

If you are familiar with web development, you'll immediately recognize the first line in **RAMA**code as a comment. Just like in many other programming languages, **RAMAscript** will treat any line of code starting with **//** as a comment that does not affect the functionality of the code. Comments are a place for developers to insert information, usually about how specific parts of the code work.

Following the first comment is our first function, _class_. We use this function to create an object that can store information and attributes, which we will define later. Pay close attention to the syntax. Functions in **RAMA**script are typed in lowercase. After any function, you can add a label that will allow you to identify the instance of the function you are creating. In this case, we are calling the class a Message. Notice the syntax for labels; they start with an uppercase.

The third line of code is indented. **RAMA**script uses indentation for grouping statements. This means that the line _string Content_ applies only to the class Message, which we defined in the previous line.

The next function we use for our Message Board app is _background_. The quoted value after the function is the hexadecimal value for the yellow color of the background in the Live View.

The function _column_ is used to arrange visual elements, which we will call boxes, on the screen. The function creates a column for each box. If only one box exists, it fills the screen. As you add boxes, the column function takes care of arranging them dynamically, allowing for the layout to change in accordance to the screen size and orientation.

Next on **RAMA**code is the _div_ function. The _div_ function inserts a visual element, or box, into the screen. Notice how, in this case, the following chunk of code, which defines the parameters for the box created, is not indented. The reason for this is simple. Boxes do not need indentation because, as visual elements, they relate to the previous line of code by default. The following functions (_text, color, fontSize, fontWeight and margin_) all affect the box we created with the function _div_.

The next function on **RAMA**code is _input_, followed by the label _Text_. It inserts a box for data input. Since it's a visual element, the following functions also automatically affect it without the need for indentation.

Now that we've studied functions to create visual elements, it's time for more complex functions. The following function, _key_, defines what happens when you press the targeted key, in this case, "Enter". Since the function _key_ is not a visual element on screen, the following lines of code that relate to it are indented. The _new_ function in the next line creates an object of the Message class we defined earlier, labeled MyMessage.

The next line of code has two functions, _write_ and _read_. We use the _read_ function to obtain the value currently entered in the input we labeled earlier as Text, then the _write_ function to store that information into _MyMessage.Content_ (here, the period tells **RAMA** to look up the _Content_ string inside our _MyMessage_ object and store the information there). Finally, we use the _clear_ function to delete the text inside the input once it's been properly stored.

The next function, _query_, reads the data from our object of the Message class, MyMessage, and creates a 12-item list.