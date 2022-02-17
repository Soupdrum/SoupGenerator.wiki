# Welcome to the Soup Generator wiki!

## 🧐 About

This module is still in developement, but will ease the process of creating filler content to help developers build and test their programs. 

## TODO
- Method to **create paragraphs** using different phrase structuring
- Method to incorporate various **code injection** (sql, bash, etc) techniques for vuln testing (*no malicious injections included*)
- Method to **create random JPG** using numpy arrays, with specifiable size
- Method to **create binary and bytecode** which can be interpreted without error

## 🏁 Getting Started

See deployment for notes on how to deploy the project on any system.


## 🎈 Usage

This is in early dev, so its still pretty straight forward. </br> See [deployment](#deployment), or get a 6 digit number using `soupgenerator.Text.number(6)` </br>
Or a Noam Chomsky phrase structured phrase using `soupgenerator.Phrase.noam()` </br>
Or a random image file in any size `soupgenerator.SoupImage(1080, 720, 'images/image.png`)

Since SoupImage is a random arangement of pixels, theres a possibility that you might get an image from the past, future or anything that could be in image form. Chances are, you wont ever see anything but static though.

Complete documentation will be on [on the website](https://soupdrum.github.io/soup-generator/)

## 🚀 Deployment

We're still doing a lot of testing, so currently the best way to deploy is to simply drop the soupgenerator.py file into your project file, make sure you add the csv files from /libs to your project also. </br> Then you just `import soupgenerator` 

## ⛏️ Built Using

- Python

## ✍️ Authors

- [@FurtivePhallus](https://github.com/FurtivePhallus) - Idea & Initial work

## 🎉 Acknowledgements

- Thanks to everyone ever
