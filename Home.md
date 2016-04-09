# **Welcome to the jirateamview wiki!**  

The initial inspiration for this project came from a frustration with the current version of JIRA Service Desk. There is no way for a customer manager to view all the requests submitted by his/her team unless they are added as request participants. This felt like a very clunky solution to me.  

This challenge gave me the opportunity to build a standalone web app that could be used to view these issues, and provide a platform to build a flexible reporting dashboard. The app will use the JIRA REST API. A Node.js backend will query this API and return the data to AngularJS front-end. A configuration screen will allow users to provide a valid JIRA user credential that has permission to view the data they need.  

## **Phase 1 - Build MVP App**
This app will return a table of JIRA Service Desk issues that are returned by a JQL search in the JIRA REST API. We will firstly build the Node.js backend, following TDD style development and using the Jasmine test-runner.

## **Phase 2 - Build Angular Frontend to Display Issues Table **
The Node.js app will return JSON data. An Angular MVC app will display this as a table.

## **Phase 3 - Add Master-Details View **
Allow user to click on issue and see more detail

## **Phase 4 - Add User Configuration **
Allow users to register and customize certain aspects.
