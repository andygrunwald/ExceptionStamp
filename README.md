> [!WARNING]
> **This repository is archived (December 2026).**
> It has not been actively developed for several years and I no longer use or maintain it.
> The code stays available for reference; feel free to fork it if you want to continue the work.

# ExceptionStamp

A unique code / ID for your exceptions.
Demo available at [andygrunwald.github.io/ExceptionStamp](https://andygrunwald.github.io/ExceptionStamp).

![ExceptionStamp](./img/screenshot.png "ExceptionStamp example of 2015-06-14 6:47:32pm")

## What is it in detail?

Every developer who interacts with [exceptions](https://en.wikipedia.org/wiki/Exception_handling) knows the problem: You need a unique number for your exception to determine it in the whole application. 

A smart concept is to use the [unix timestamp](https://en.wikipedia.org/wiki/Unix_time) at the time of implementation of the exception as a application wide unique number. 
This is used by some open source projects e.g. [TYPO3](http://typo3.org/) and [FLOW](http://flow.typo3.org/).
[Robert Lemke](https://twitter.com/robertlemke) described this concept in a blog post: [Exceptional usefulness](http://buzz.typo3.org/people/robert-lemke/article/exceptional-usefulness/).

## Why you created this?

Because every time i need a timestamp i created a single file which returns the current time as one number. 
Every time i waste time for the same thing. 
To do the same could be boring ;) 
And of course is this a little finger exercise and playground for myself to try [JQuery](http://jquery.com/) and [HTML5Boilerplate](http://html5boilerplate.com/).

## Why a client side timestamp?

To create the possibility to use it [offline](http://exceptionstamp.andygrunwald.com/download/exceptionStamp.zip) and without a webserver.

## Are there alternative ways?

Yes of course.
There are 1000 ways out there to reach this goal.
Some of them are ...

### Use PHP

```sh
$ php -r 'echo time();'
```

### Use bash

```sh
$ date +%s
```

### Alfred app on Mac

See [mwaterfall/alfred-datetime-format-converter](https://github.com/mwaterfall/alfred-datetime-format-converter).

## Is this state of the art development?

In my opinion: Not really, you can do it better.

This project was created in September, 2011.
The main purpose was to learn something new.
This was a success.
Since September 2011 i learned a lot.
The changes i made in June 2015 are things i learned in the time like:

* Added a license
* Make a useful README
* Host this on github pages

I highly recommend to build things if you want to learn something new.
Get a project and start hacking!

## Who built it?

Andy Grunwald, [andygrunwald.com](http://andygrunwald.com)

## License

This project is released under the terms of the [MIT license](http://en.wikipedia.org/wiki/MIT_License).