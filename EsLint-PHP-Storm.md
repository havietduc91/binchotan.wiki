# Enable eslint plugin:

* In PhpStorm IDE, go to File -> Settings -> Languages & Frameworks -> JavaScript -> Code Quality Tools -> ESLint

![screenshot from 2017-04-13 23-50-15](https://cloud.githubusercontent.com/assets/24927510/25018576/d0f4c640-20b1-11e7-9ccd-2ec58feab532.png)

* Click "Enable" checkbox.

* If field "Node Interpreter" or "Eslint package" is empty, check to see if you have installed node.js and run npm install correctly.

* In configuration file options, select "Automatic search"

* Click "OK" to finish.

* Disable all other linting options in "Code Quality Tools" (JSLint, JSHint, JSCS...)

* Now, you should see warning whenever eslint find your code not conform to style.

![screenshot from 2017-04-14 01-23-07](https://cloud.githubusercontent.com/assets/24927510/25018589/d55ef75a-20b1-11e7-91aa-0ef5f49ab054.png)

* You can also use PhpStorm IDE to fix some trivial eslint problems

![2017-04-14-012810_1366x768_scrot](https://cloud.githubusercontent.com/assets/24927510/25018736/4fc252a8-20b2-11e7-9349-fa6566802f2f.png)

# Happy coding :)