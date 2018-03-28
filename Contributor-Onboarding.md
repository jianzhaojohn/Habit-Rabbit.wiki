# Getting Started
Please do the following before continuing:
* read [our collaborator guidelines](https://github.com/jianzhaojohn/Habit-Rabbit/wiki/Collaborator-Guidelines) for expected procedures
* read [our README](https://github.com/jianzhaojohn/Habit-Rabbit/blob/develop/README.md) for information on how to run, build and test code
* and [download Android Studio](https://developer.android.com/studio/index.html)

# Frontend
We will be using Android Studio to develop our frontend.

    Habit-Rabbit/app/src/main/
    ├── java/comjianzhaojohnhabit_rabbit/httpsgithub/habit_rabbit/
    |   └── ...  
    ├── res/
    |   ├── layout/
    |   |   └── ...
    |   ├── minmap-hdpi/
    |   └── ...  
    ...
    ├── AndroidManifest.xml
    ...

* In the `layout` folder are the XML files, the code which the consumer directly sees, which correlate directly to every page of the app.

* In `java/comjianzhaojohnhabit_rabbit/httpsgithub/habit_rabbit/` lies the Java code, the underlying functionality to the XML files, including but not limited to, animation declarations, variable declarations, and constructors. In the `minmap` series of folders are the PNG image resources that our app relies on.

* The AndroidManifest.xml file describes the essential information about the app to the build tools and Android OS and is necessary. Editing the AndroidManifest file may be necessary depending on what you're changing with the build.

# Backend

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE svg
PUBLIC "-//W3C//DTD SVG 1.1//EN"
       "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg viewBox="101 317 469 572" width="368px" height="255px" xmlns="http://www.w3.org/2000/svg" version="1.1">
   <line x1="366" y1="414" x2="356" y2="414" style="stroke:#bbb;stroke-width:1;"/>
   <line x1="229" y1="527" x2="219" y2="527" style="stroke:#bbb;stroke-width:1;"/>
   <line x1="356" y1="414" x2="229" y2="527" style="stroke:#bbb;stroke-width:1;"/>
   <line x1="358.5" y1="414" x2="362.03553390593" y2="417.53553390593" style="stroke:#bbb;stroke-width:2;"/>
   <line x1="358.5" y1="414" x2="362.03553390593" y2="410.46446609407" style="stroke:#bbb;stroke-width:2;"/>
   <line x1="224" y1="527" x2="227.53553390593" y2="530.53553390593" style="stroke:#bbb;stroke-width:2;"/>
   <line x1="224" y1="527" x2="227.53553390593" y2="523.46446609407" style="stroke:#bbb;stroke-width:2;"/>
   <line x1="204" y1="362" x2="214" y2="362" style="stroke:#c00;stroke-width:1;"/>
   <line x1="356" y1="394" x2="366" y2="394" style="stroke:#c00;stroke-width:1;"/>
   <line x1="214" y1="362" x2="356" y2="394" style="stroke:#c00;stroke-width:1;"/>
   <line x1="211.5" y1="362" x2="207.96446609407" y2="365.53553390593" style="stroke:#c00;stroke-width:2;"/>
   <line x1="211.5" y1="362" x2="207.96446609407" y2="358.46446609407" style="stroke:#c00;stroke-width:2;"/>
   <line x1="361" y1="394" x2="357.46446609407" y2="397.53553390593" style="stroke:#c00;stroke-width:2;"/>
   <line x1="361" y1="394" x2="357.46446609407" y2="390.46446609407" style="stroke:#c00;stroke-width:2;"/>
   <rect width="88" height="20" x="366" y="364" style="fill:#007;stroke:black;"/>
   <text width="88" height="20" x="371" y="378" style="fill:#fff;" font-family="Arial" font-size="16px"> habits</text>
   <rect width="88" height="20" x="366" y="384" style="fill:#aea;stroke:black;"/>
   <text width="88" height="20" x="371" y="398" style="fill:black;" font-family="Arial" font-size="16px">habit_id</text>
   <rect width="88" height="20" x="366" y="404" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="418" style="fill:black;" font-family="Arial" font-size="16px">email</text>
   <rect width="88" height="20" x="366" y="424" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="438" style="fill:black;" font-family="Arial" font-size="16px">habit</text>
   <rect width="88" height="20" x="366" y="444" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="458" style="fill:black;" font-family="Arial" font-size="16px">description</text>
   <rect width="88" height="20" x="366" y="464" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="478" style="fill:black;" font-family="Arial" font-size="16px">period</text>
   <rect width="88" height="20" x="366" y="484" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="498" style="fill:black;" font-family="Arial" font-size="16px">times</text>
   <rect width="88" height="20" x="366" y="504" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="518" style="fill:black;" font-family="Arial" font-size="16px">reminder</text>
   <rect width="88" height="20" x="366" y="524" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="371" y="538" style="fill:black;" font-family="Arial" font-size="16px">start_time</text>
   <rect width="88" height="20" x="116" y="332" style="fill:#007;stroke:black;"/>
   <text width="88" height="20" x="121" y="346" style="fill:#fff;" font-family="Arial" font-size="16px"> record</text>
   <rect width="88" height="20" x="116" y="352" style="fill:#aea;stroke:black;"/>
   <text width="88" height="20" x="121" y="366" style="fill:black;" font-family="Arial" font-size="16px">task</text>
   <rect width="88" height="20" x="116" y="372" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="121" y="386" style="fill:black;" font-family="Arial" font-size="16px">date</text>
   <rect width="88" height="20" x="116" y="392" style="fill:#aea;stroke:black;"/>
   <text width="88" height="20" x="121" y="406" style="fill:black;" font-family="Arial" font-size="16px">time</text>
   <rect width="88" height="20" x="131" y="477" style="fill:#007;stroke:black;"/>
   <text width="88" height="20" x="136" y="491" style="fill:#fff;" font-family="Arial" font-size="16px"> user</text>
   <rect width="88" height="20" x="131" y="497" style="fill:#aea;stroke:black;"/>
   <text width="88" height="20" x="136" y="511" style="fill:black;" font-family="Arial" font-size="16px">user_id</text>
   <rect width="88" height="20" x="131" y="517" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="136" y="531" style="fill:black;" font-family="Arial" font-size="16px">username</text>
   <rect width="88" height="20" x="131" y="537" style="fill:none;stroke:black;"/>
   <text width="88" height="20" x="136" y="551" style="fill:black;" font-family="Arial" font-size="16px">password</text>
</svg>

    Habit-Rabbit/
    └── php file/

Backend functionality to the server is located here and has mostly been taken care of.