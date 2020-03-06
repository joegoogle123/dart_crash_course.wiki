# Foreword
This project will serve as an introduction to programming in __Dart__. This is actually my attempt to learn __Dart__ and it is my hope that in writing about Dart's semantics and quirks I can come to better understand the language itself. I have always been a firm believer in the saying 
> If you can't explain it simply, you don't understand it well enough.
>
> -- <cite>Albert Einstein</cite>
# Why Dart? : A Brave New World
Dart is a relatively new language, created by Google for internal application development. It first appeared sometime in 2011 when Google open-sourced the language and only recently has seen a spike in usage due to the rising popularity of __Flutter__, a front-end web application development framework. __Flutter__ provides developers a single SDK for mobile application development and web development. The SDK provides an interface to layout UI's without the use of __HTML__ or __CSS__. 

Before Flutter, application developers had to learn Java for Android development and then learn either Objective C or Swift for IOS development. This leads to longer development times and fragmentation of application quality for many enterprises trying to create universal applications. Flutter or more specifically Dart supports transpiling to Javascript implying it is possible to write Dart once and create the UI for websites, phones, and tablets all in one language! Moreover, similar to __NodeJs__, Dart SDK ships with standalone Virtual Machine which means we can write server-side Dart. Long story short, it is possible for a small dedicated team to learn only one language if they're trying to ship an application!

# Project Structure
The repository will be comprised of several Dart packages which will correspond to lessons. The wiki will have a single page for each Dart package explaining terms and concepts central to that particular lesson. Each package consists of examples that demonstrate concepts outlined in the wiki and then a mini-project for the motivated to complete. There will be unit tests to ensure code works as expected.