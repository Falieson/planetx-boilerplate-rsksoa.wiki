Features | PlanetX Boilerplate RSKSOA
======

Core Settings and Modules (based on PX Crater)
------

<!-- TOC depthFrom:1 depthTo:3 orderedList:false updateOnSave:true withLinks:true -->

- [Settings](#settings)
  - [Continuous Integration](#continuous-integration)
  - [Config](#config)
  - [Webpack](#webpack)
  - [ESlint](#eslint)
  - [Babel](#babel)
  - [Flowtype](#flowtype)
  - [Jest](#jest)
- [Modules](#modules)
  - [Counters](#counters)
  - [Auth/Accounts](#authaccounts)
  - [backgrounds](#backgrounds)
  - [utils](#utils)

<!-- /TOC -->

---

# Settings

## Continuous Integration

- [ ] .travis.yml
- [ ] coveralls
- [ ] greenkeeper

## Config
- [ ] .gitignore
- [ ] settings.test.json :: web server settings
- [ ] settings.production.json :: web server settings

## Webpack
- [ ] module aliases
- [ ] DRY webpack

## ESlint
- [ ] es2017 preferences
- [ ] modularized into package `eslint-config-planetx`

## Babel
- [ ] es2017 support
- [ ] modularized into package `babel-preset-planetx`

## Flowtype
- [ ] react
- [ ] javascript

## Jest
- [ ] setup
- [ ] app unit tests
- [ ] counter unit tests
- [ ] integration tests

# Modules

Core Modules included with every install of planetx-boilerplate-rsksoa

## Counters
- [ ] counters: counter CRUD and conterList
- [ ] counters: redux
- [ ] counters: collections
- [ ] modularized into package `planetx-react-counters`
- [ ] counters: rxjs & recompose
- [ ] counters: all vs sessionId vs userId
- [ ] multiUser: lock selected counter so others can't select/edit it
- [ ] multiUser: list of active sessionIds & what counter the user is editing
- [ ] counters: handle error state

## Auth/Accounts
- [ ] auth: redux-form (industrialize it)
- [ ] auth: redux (integrate with px-shell & px-rsksoa)
- [ ] modularize into package `planetx-react-materialui-auth`
- [ ] auth: Passport

## backgrounds
- [ ] randomly generated space background

## utils
- [ ] lang: array.spliced()
- [ ] lang: joinArrayWithSeperator
- [ ] redux: asyncActionTypes
- [ ] redux: actionTypeFactory
