Purpose 
-------

This tutorial helps you to start using CRISTAL-iSE as quickly as possible. It will guide you through the steps of creating your first Items. 

##Pre requisite

To get started first you need to follow the [Getting Started](/cristal-ise/kernel/wiki/Getting-Started) document to intsall a CRISTAL-iSE server with these 5 modules: kernel, ldap, xmldb, gui and dev

##Introduction

We are building a healthcare application, and one of the first element to create is a Patient with some vital infomration like name, national insurance numnber, sex and date of birth. In a development environment like Rails, which is based on the Model-View-Controller paradigm, you create a class to store your model data, which will create the corresponding database table. In CRISTAL-iSE this is done rather differently, because it implements the [Description-driven approach](Description-driven+Systems). 

Description-Driven building blocks

In CRISTAL-iSE everything is orchestrated by a [[Workflow]] and its [Activities](Activity). The Workflow and its constituting Activities define the LifeCycle of your business object, in this case the Patient. 

Such LifeCycle can be as simple as a unordered list of Actities or as complex as 

