# ⚠️ Do not attempt this challenge, it is a work in progress ⚠️ 

Welcome to the Code4Community technical take-home challenge.

Unlike traditional take-home challenges, we aim to be fair to everyone regardless of their prior experiences. Therefore, this "challenge" will function more like a web dev tutorial. We'll walk through the creation of a fully functional web application.

For this challenge, you will be building a URL shortener like [bit.ly](bit.ly). Users will be able to input any URL they would like, and your service will produce a shorter URL that redirects to the original URL.

Here's an outline of what to expect:

0. Project setup
1. A basic user interface in React
2. Backend logic to store original URLs, and produce shortened URLs
3. Enhancing the user interface with a component library
4. Refactoring for peristence

The project is designed to be finished within one focused session of coding, or over the course of multiple days as needed. There is no time limit to the challenge besides the deadline posted on our website for developer applications (visit the website for more).


## Project Setup

Code4Community primarily uses Node and Typescript. Our monorepo is managed through a framework called Nx, which makes adding new projects (as you are about to do) very easy!

It also makes setup easy! First go ahead and install Node 18.x here: https://nodejs.org/en/download

<img width="1722" alt="image" src="https://github.com/Code-4-Community/everything/assets/23691775/bc7ca212-ef58-4ba6-b416-485ffd93a799">


Double check you installed Node and `npm` by installing `yarn` (another package manager we'll use later).

In your terminal run:
```sh
npm install --global yarn
```

You may need elevated privileges, but otherwise if you did the above steps correctly then this will run fine!

---

Use your Github account to fork this repo. Forking the repo will create a copy that _you_ own! This will allow you to make changes as needed, without needing our approval to edit.

![image](https://github.com/Code-4-Community/everything/assets/23691775/77841ebb-96b5-40b2-9abe-97fe21eda071)

> ⚠️ Make sure that at this point, you are working off your *forked* repo. Not the original.

Then go ahead and clone to repo to your local machine. Use your terminal, or Github Desktop, whatever works best for you.

<img width="1697" alt="image" src="https://github.com/Code-4-Community/everything/assets/23691775/742cd80c-7053-471f-873d-9efba9d4361a">


---

Open up the repo on your local machine using your interface of choice. If you have no idea what to use, try Visual Studio Code, or JetBrain's Webstorm/IntelliJ.

In the *root directory* of the repo, run `yarn install`, which will begin the process of downloading hundreds of Javascript libraries onto your computer! This will take time, so be patient.

Once you finish successfully, you're ready to start building ✅ 

## A basic user interface in React

We're going to set up a new project using Nx, a tool to manage projects and shared dependencies efficiently.

In the *root directory* of the repo, run the following commands:

```sh
yarn global add nx@latest # So that you won't need to prefix your nx commands with yarn all the time!
```



