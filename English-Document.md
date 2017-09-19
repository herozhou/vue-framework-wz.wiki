# vue-framework-wz #


[![TeamCity CodeBetter](https://img.shields.io/teamcity/codebetter/bt428.svg)]() [![npm](https://img.shields.io/npm/dw/localeval.svg)]() [![npm](https://img.shields.io/npm/v/npm.svg)]() [![Chrome Web Store](https://img.shields.io/chrome-web-store/stars/nimelepbpejjlbmoobocpfnjhihnpked.svg)]()

**[online-website](https://herozhou.github.io/vue-framework-wz/)**

**This project is a background management framework, integrated rights management, login function, industrial UI components, node-cli and other functions, it is recommended to use。**

> **Attention**：Easy to front-end debugging, so the data request is used Mock.js simulation。**If you need to request an external api please remove the mock file**。


## Features
- **👍wz-cli👍**（wz-cli helps you install / remove components more easily）
- **Industrialized UI components**（Get started without having to make your own wheels）
- **Adaptive layout**（Perfect fit large and small screen）
- `Login/Logout`
- `Permission Validation`
- `Tinymce  editor`
- `Markdown editor`
- `Dynamic sidebar`（Support multi-level routing）
- Breadcrumbs
- JSON-Tree-View
- echartjs 
- 404 pages
- **The table data is exported directly to cvs**
- `Multi-environment build`
- Mock.js
- Cool Hover Button

## Run  
```bash
    # clone project
    git clone https://github.com/herozhou/vue-framework-wz.git

    # install node_modules
    npm install
  
    # run your project
    npm run dev


```
Browser access http://localhost:9001

## wz-cli
**Please use wz-cli when the structure is not changed at the beginning of the project**

```
    # After npm install  then
    npm link
   
    # then 
    wz remove -p Tinymce  //remove Tinymce editor
    wz remove -p Mockjs  //remove Mock.js plugin 
    wz  -h show all help
```
There are currently uninstallable plugins: Tinymce|Markdown|Mockjs|Jsontree
Easy to develop compact volume

## Build 
```bash
    # Publish the test environment with webpack ananalyzer
    npm run build:sit-preview

    # Build the build environment
    npm run build:prod
```



## Directory Structure
```shell
├── bin                       // wz-cli with node 
├── build                      // Build related
├── config                     // Configuration related
├── src                       
│   ├── api                    // api 
│   ├── components             // UI components
│   ├── mock                   // Mock.js
│   ├── router                 // vue-router
│   ├── store                  // vuex
│   ├── utils                  // Global common methods
│   ├── containers              // Layout
│   ├── view                   // views
│   │    ├── charts             //echart
│   │    ├── components         //views-components
│   │    ├── login              //login
│   │    ├── errorPages           //404pages
│   │    └── permission        //Permission test view
│   ├── App.vue                // vue entry
│   └── main.js                // vue entry
├── static                     // Static resource
│   ├── bower_components        //qiniu SDK
│   ├── css                     //css
│   ├── js                      //js
├── .babelrc                   // babel-loader
├── eslintrc.js                // eslint
├── .gitignore                 // gitignore
├── favicon.ico                // favicon
├── index.html                 // webpack entry html
└── package.json               // package.json

```
## Preview 

#### Adaptive layout

![Adaptive layout](https://github.com/herozhou/JAVA-HTML-/blob/master/src/gifs/index.gif)

#### Rich feature table

![Rich feature table](https://github.com/herozhou/JAVA-HTML-/blob/master/src/gifs/table.gif)

#### Cool login 

![Cool login ](https://github.com/herozhou/JAVA-HTML-/blob/master/src/gifs/login.gif)

#### Cool echart

![Cool echart](https://github.com/herozhou/JAVA-HTML-/blob/master/src/gifs/echart.gif)


#### editor

![editor](https://github.com/herozhou/JAVA-HTML-/blob/master/src/gifs/editor.gif)



**[more demo](http://herozhou.coding.me/vue-framework-wz/#/dashboard)**

## About me 

```javascript
  const herozhou = {
    blogName  : `herozhou工巧`,
    blog : `https://www.cnblogs.com/herozhou`,
    email:`Zhouhero@hotmail.com`,
    School:`NCHU",
    Grade:`Junior`
  }
  //Have any questions please issues or email me directly
 //Is developing a series of projects to help novice learning front end, with everyone to become a large front-end engineers, intends to follow me, together💪

```


## Thanks 

* [iView](http://mouapp.com/) 
* [jquery](http://jquery.com)

## License

MIT
