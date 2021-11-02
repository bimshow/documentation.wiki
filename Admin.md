# Objective

Bimshow admin toolbox to manage user, monitoring, projects, tickets, textures

# Features and status 

## icon meaning
✔️ done and validated
🚧 in progress
🐞 implemented but bug
💡 idea for future
❓ status unknown

## General

### link: https://admin.dev1.bimshow.io
### ✔️ personal menu
  * logout

##  Overview Interface
### ✔️  visits statistics
  * projects loaded by users
    * today
    * current month
    * current year
    * total
### ✔️  Top 5 projects
  * name
  * number total of visits

## Users

### ✔️  list of users
  * name
  * email
  * id
  * creation date
  * last login
  * number of projects
### 🐞 ❓ select a user
  * user's details
    * avatar picture
    * ID
    * name
    * email
    * creation date
    * last login
    * number of projects
    * set level
    * 🐞 storage
    * 🐞 ❓ list of projects
      * error message
      * name
      * Porject ID
      * Storage size
      * actions
        * open in bimshow
        * ❓ delete
   
## ❓ Projects

## ❓ Behaviour

## Monitoring tools

### ✔️ access zabbix monitoring API
### 🐞 list of last 20 alerts
  * Action ID
  * Alert ID
  * Time
  * Subject
  * Message

## API services

### Logs

### ✔️ for each service get last logs
  * enter the number of last characters you want

### API Doc

### ✔️ for each service get the associated API Doc

## Textures

### ✔️ create new texture
  * name
  * metadatas
    * alpha
    * default_color
    * height
    * width
    * create new metadata
    * delete metadata
  * categories
   * create
   * add
   * delete
  * choose local texture file
### ✔️ list all categories
### ✔️ display textures for selected categories
  * delete texture
  * update picture
  * edit texture (see create new texture)

## Tickets

### ❓ list all open tickets
  * creation date
  * type
  * title
  * last event
  * status
  * ❓ user ID
  * ❓ action details
    * add event
    * set status
    * show event history
      * date
      * ❓ user ID
      * ❓ content
### ✔️ list tickets for a user
  * open tickets
  * closed tickets
### ✔️ Search for a specific ticket id