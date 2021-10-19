## Introduction

`to do`: write introduction

## Infrastructure

`to do`: write infrastructure components

## Processing

The processing follows main discord bot paradigm, based on text messages. A user will send a message in the chat, a message may be a bot command or just a text message. All messages count to increment user earnings. Each message sent increments `0.25` funds to user, in this way for each four messages sent a user completes 1 full coin that can be  used to buy items. If a message is a bot command, the bot will process that command. The commands are used to interact with the bot, which are an intermediate between the user and the database. Most commands will show data from database, such as your previous items, available items to buy, your coin count, etc.

The use case below illustrates the system main behavior:

![](https://i.ibb.co/cbGx8sv/commands-uc.png)

## Listing items

![](https://i.ibb.co/Pg1QFDK/list.png)

## Buy

![](https://i.ibb.co/JdYvbRv/buy.png)


**page under building**