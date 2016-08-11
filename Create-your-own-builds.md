# Create your own Clean-RWD build

Clean-RWD ships with a custom Grunt workflow and SCSS structure that allows you to configure many aspects of the visual layer, from colors to layout.

Experienced users can jump directly into the files. 
- The SCSS variables are documented on `/sass/init/_init.scss`
- `grunt dev` and `grunt prod` compile the CSS into the clean-rwd folder. Dev compiles nested CSS, prod minifies it.
- You can also use `grunt watch:dev` and `grunt watch:prod` as watchdogs.

This guide will help beginner users to install the required tools.

## Requirements

- Linux or Mac
- Some (little) prior experience with CLI (Command Line Interface).

## Download the project.

Grab the [latest Clean-RWD release](https://github.com/idiazroncero/ojs-cleanrwd-theme/archive/master.zip) and unzip it.

It is advisable not to unzip it _inside_ your OJS install. We are going to use the whole project (not the /clean-rwd folder, where the actual theme plugin is compiled). It is better to work _outside_ the OJS install, build your CSS and then copy it into your OJS's `/plugins/themes/` folder.

## Install the tools

1. Install [Node.js](https://nodejs.org/en/). Grunt.js needs the node package manager (npm).
2. Install [RubyGems](https://rubygems.org/pages/download). We also need the Ruby package manager for some dependencies.
3. Enter your terminal and type `npm install -g grunt-cli` to install grunt globally.
4. Type `gem install breakpoint` and `gem install compass` to install our dependencies.
5. `cd` to your Clean-RWD download (the root, not the /clean-rwd folder!) ant type `npm install`. This will install grunt's dependencies in a node_modules folder. **Unlike other commands, this needs to be typed on the right path, inside the folder of the project**
6. We're ready!

## Modify the _init file

We have our tools ready. Open your Clean-RWD copy and go to `/scss/init/_init.scss`.

This file holds a set of variables used to generate the CSS. You can think of it as a "configuration manager", a place where you can set the values of a predefined choice of options. This means you **can't create new variables**, just edit the existing (exposed) ones.

The file is sectioned, documented and mostly self-explanatory. For example, you can set background colors for different areas of the theme:

    // Background-color for the whole webpage
    $background-color: #E9E9D6;

    // Background-color for the #container wrapper
    $container-background-color: #fff;

    // Background-color for the #header wrapper
    $header-background-color: #ff9900;

    // Background-color for the #nav wrapper
    $nav-background-color: #333;

    // Background-color for the #footer wrapper
    $footer-background-color: #E9E9D6; 

You can for example change $nav-background-color to #ffffff in order to make it white.

**NOTE:** It is **important** to honor the value types. If a unit is required to be set in px or %, do it. Changing value types can result on errors and/or unexpected results.

## Compile

Ok, now you have changed some values and want to see the results.

We need to _compile_ the CSS. In other words, the .scss files you see need to be processed in order to output real, actual, new CSS with your modifications included.

Go to the CLI (your terminal) and make sure you are on the Clean-RWD root folder (you can type `pwd` to make the terminal output your present directory).

Now we are going to compile a non-minified version of the CSS in order to be able to inspect and debug it. Type:

    grunt dev

Grunt will do their tasks and output something like this:

    Running "compass:dev" (compass) task
        write clean-rwd/clean-rwd.css (0.931s)
    
    Running "postcss:process" (postcss) task
    >> 1 processed stylesheet created.
    >> 1 sourcemap created.

    Done.

Your CSS has been compiled to `clean-rwd/clean-rwd.css`. Now you can copy the whole clean-rwd folder and put it into your OJS install, inside `plugins/themes`.

**NOTE:** If you have a fresh copy, you can only copy the `clean-rwd.css` file.

Reload your page. You should see your changes.

## Other Grunt commands

    grunt prod

Will output minified CSS. Do this when you want to upload a production-ready version of your stylesheets.

    grunt watch:dev
    grunt watch:prod

Will start a watchdog. Instead of having to type on the CLI every time, this watchdog waits for changes to happen on your .scss files and then executes either `dev` or `prod` tasks.

    grunt

Will execute grunt:prod as the default task

## Please note

When editing `_init.scss` you have to know some of the inner workings and limitations of the styles.

Go to the [Variables Guide](https://github.com/idiazroncero/ojs-cleanrwd-theme/wiki/Variables-guide) to learn more.


