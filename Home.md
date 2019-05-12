# Welcome to the Javascript-methods-on-prototypes- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-new-agnostic/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

It is recommended to use javascript`s [prototype](https://github.com/Incrementis/Javascript-prototype-and-instance-/wiki) when implementing methods or member variables  within functions-classes.

📕 One reason to do that could be the reducing of memory usage.

## Here follows two code examples

**First code snippet**

```javascript

function MyClass()
{
    this.attribute = true;
}

//Both have an own member variable "attribute"
var MyFirstInstance = new MyClass();
var MySecondInstance = new MyClass();

```


**Second code snippet**

```javascript

function MyClass()
{}

//Here is the difference to the first code snippet
MyClass.prototype.attribute = true;

//Both have no member variable "attribute", 
//but access to the variable "prototype.attribute"
var MyFirstInstance = new MyClass();
var MySecondInstance = new MyClass();
```

The first code snippet should have more memory demands then the second one.
The reason for that it seems is that, that the member variable _**attribute**_ in the first code snippet exists in both instances (sum is two variables in memory), while in the second code snippet both instances should only have access to the variable _**prototype.attribute**_ (sum is only one variable in memory).


# Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-methods-on-prototypes-/blob/master/wiki_images/Figure1.png)

* Radio 🅱️utton "_Healthy Growth_" is the option to be selected for storing class methods in prototype

* Radio 🅱️utton "_Unhealthy Growth_" is the option to be selected for storing class methods with the keyword _**this**_

* The input in area "_Select Number of Growth_" defines how many instances of the specific class depending on options within the area "_Select Type of Growth_" will be generated

* 🅱️ utton "_START_" generates the instances

* 🅱️ utton "_REFRESH_" refreshes the page (for cleaning memory)


The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

## Memory Usage Test

1. Open up an [Incognito window](https://www.laptopmag.com/articles/how-to-use-incognito-windows-in-chrome)
2. Start this projects "**index.html**" within Incognito window
3. Press F12 on your keyboard to open up chromes debugging tools.
4. Left click the item [_memory_](https://developers.google.com/web/tools/chrome-devtools/memory-problems/memory-101) in the debugging tools.
5. Use the option "_Heap snapshot_" and press the button ![ERROR: No image found!](https://github.com/Incrementis/Javascript-methods-on-prototypes-/blob/master/wiki_images/Figure2.png) to generate a file.
6. Generate instances and make another heap snapshot. The second file should be larger in size now.
7. For more detailed heap analyzis, please check out the sources beneath.