This class is responsible for the login screen of the game, it receives an ID and game level from the user and automatically starts the game.
In case the values for the ID or the level are invalid the MyLabelError is responsible for popping an error message, letting the user know he inserted
invalid values, valid values are integer values.
There is no need to create an instance of this class, running the game automatically creates and instance, and dispose of it when it fulfilled it's purpose.

Here's a picture of the login screen: 

![LoginScreen](https://user-images.githubusercontent.com/74153075/102723642-f773d280-4311-11eb-9b52-b44aa6d98a01.jpeg)

In case the user inserted an invalid value: 

![LoginScreenWrongInput](https://user-images.githubusercontent.com/74153075/102723769-30f90d80-4313-11eb-83d3-c2cb9acd2ef9.jpeg)

This is the window message that will pop:

![ErrorScreen](https://user-images.githubusercontent.com/74153075/102723792-5dad2500-4313-11eb-9828-e396862cca93.jpeg)

That's pretty much all you need to know in order to start the game!