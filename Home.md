# Aye Aye Api
### RESTful API's done easy

1. [What is Aye Aye Api?](#what-is-aye-aye-api)
2. [How can Aye Aye help you?](#how-can-aye-aye-help-you)
3. [Getting started](https://github.com/AyeAyeApi/Api/wiki/Getting-Started)
    1. [Pre-requisites](https://github.com/AyeAyeApi/Api/wiki/Getting-Started#pre-requisites)
    2. [Installation](https://github.com/AyeAyeApi/Api/wiki/Getting-Started#installation)
    3. Hello World
4. Core documentation
    1. Controllers
    2. Self Documentation
    3. Formatters
    5. Exceptions
5. Recommendations and best practices

## What is Aye Aye Api?

Aye Aye Api is a light weight framework for creating RESTful API's in PHP.

It is designed with the core idea that it should be as simple to use as possible. In fact, it's controllers are made in such a way that you need only consider what data you need, and what data you want to return. You shouldn't need to think about what format you want to receive that data in, or what format the user would like you to return your data returned.

Aye Aye will process in coming data, use reflection to work out what data you require, pass that data to your endpoint, and then process the returned data in to a format acceptable to your user. Aye Aye will even read your documentation and pass it back to the end user so they can understand how your API works.

## How can Aye Aye help you?

### Accelerated development

Because you don't need to worry about how you will be sending and receiving data, you can focus on your application's core logic. This saves a huge amount of time. Furthermore, if you write a generic endpoint the functionality of which is useful elsewhere in your application (for example, get user by username), then you can just call that endpoint. As with any method in your application, it takes data and returns data, you don't have to worry about it being pre-formatted (that only happens as a final step).

### Separation of responsibilities

The web is changing. It's rare now to create a website without an API service. Why do all of that work twice? By completely separating out your PHP back end from your front end, not only can your front end use the exact same tools as your desktop app (for example), but your front end developers don't need to learn any PHP, they don't need to learn a tempting engine, and they don't need to learn a complex project file structure.

Similarly, your PHP developers do not need to think too much about things like passing parameters to templates, etc. For example, if your front end needs to know the user, they can load it once and cache it. If they then want to see the users messages, they can load that separately. No one needs to think how you need a user and messages and anything else.

Additionally, if you ever want to start from scratch with your website, you don't need to throw out the back end with the back end with everything else.