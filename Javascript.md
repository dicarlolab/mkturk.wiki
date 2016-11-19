## Choosing Javascript

Javascript was chosen as the main programming language for mkturk. As the language of the web, javascript has several advantages. There is a large developer and user community behind the language leading to noticeable improvements every year and an ever expanding list of APIs. The drive toward mobile devices and wireless solutions for computing has contributed to innovation in javascript. These advances have helped offset the historical critique that javascript wasn't as advanced as other languages. We strongly recommend you look into different options for yourself before taking the plunge with javascript. Many power users may find it limiting or be much more fluent in a preferred language. In that case, you may want to consider building an app and using something like Python or Java. We chose javascript because it is quick to get off the ground and works in the browser reducing the headaches of install and cross-device compatibility.

In fact, we are finding that the choice between programming languages is becoming more and more blurred. We are encouraged by the recent availability of new cross-platform solutions. [Electron](http://electron.atom.io/) allows a javascript web app to act more [like a regular app](https://www.youtube.com/watch?v=8YP_nOCO-4Q&feature=youtu.be) and access the system hardware. [PhoneGap](http://phonegap.com/) can do the same and is more geared toward compatibility with mobile devices. In the other direction, [Xamarin](https://www.xamarin.com/) (or [Ionic](http://ionicframework.com/)) can take your app and make it compatible across a wide range of settings. Given these options, any choice of programming language can be a good choice. In the future, one can hybridize and get the best of both the web app and native app worlds.

## Getting started with Javascript
We recommend developing html/javascript web apps in Chrome. Chrome and Firefox typically keep up with the latest javascript features. If in doubt, you can always check whether your browser & version have a particular function by going to caniuse.com.

Under chrome://flags, enable experimental javascript ("Enable web pages to use experimental JavaScript features"). This just ensures you have access to the latest javascript functions such as async/await. Also, enable Web Bluetooth ("Enables Web Fluetooth which could allow websites to connect to and control Bluetooth devices around you") if you will use any bluetooth devices. Chrome now has a good bluetooth API that is starting to reach maturity.

That's it, no real software installs, library dependencies, or purchase required. just load up your web app and then open the Chrome DevTools to debug and track the internals of your web app (alt-cmd-i on apple, ctrl-shft-i on pc). I would recommend reading about how to use the DevTools for debugging and memory/network/rendering performance.

You'll find the DevTools to be so great that when you go to test your web app on a phone or tablet, you'll be disappointed that they are not available there. You have two choices here. You can either simulate a mobile device within DevTools on chrome desktop or you can use remote debugging via usb connection from your desktop to the mobile device. If you choose to do remote debugging, then you will need to activate developer mode on your phone/tablet and then navigate to chrome://inspect on your computer's chrome browser.





