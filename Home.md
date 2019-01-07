## Introduction

[Frida](https://frida.re/) is a popular cross-platform dynamic instrumentation
framework. While Frida is a handy tool that enables security researchers to
perform different kinds of dynamic testing, including function hooking and
interception, using it during mobile application assessments can be a chore.
Such work often involves a slow, tedious process of writing Frida scripts
themselves, which primarily take one of two forms: a self-contained tool
leveraging Frida's client APIs, or batches of JavaScript to be injected by one
of the core Frida command-line tools. The former require a fair amount of glue
code to inject the actual scripts, and the latter often results in a large
amount of disorganized hook code. Additionally, in both cases, the JavaScript
code itself often requires a large amount of boilerplate for every function
hook.

To tackle this complexity, I wrote House, a runtime mobile application analysis
toolkit with a Web GUI that is powered by Frida and written in Python. House is
designed for helping assess mobile applications by implementing dynamic function
hooking and intercepting and intended to make Frida script writing as simple as
possible.