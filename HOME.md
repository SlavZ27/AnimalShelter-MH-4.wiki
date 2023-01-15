# AnimalShelter-MH-4
![AnimalShelter-MH-4](https://i.pinimg.com/736x/2e/ad/20/2ead20915045117b6c15b34572f3d0e1.jpg)

## [1.1] The main description.

This project implements the use of bot telegrams
for the needs of the Shelter. 
The fundamental idea is that due to the fact that 
the Telegram service itself is widespread everywhere.
This allows any user to conveniently and quickly
find out information about the animal shelter and how 
to take a pet. Also, be able to quickly and easily 
contact a volunteer working at the shelter and 
qualitatively monitor the conditions in which the 
animals that the users have taken live.

## [1.2] The content of the project and its purpose.
The main goal of the project is to
simplify the work of volunteers as much as possible, to help
potential clients
find a pet and shelter as easily and quickly as possible. Using at
the same time an accessible and very popular application.

This project at the moment of development, the project
contains these classes in working order.

1. service 
   1. [CallRequestService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/CallRequestService)
   2. [ChatService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/ChatService)
   3. [CommandService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/CommandService)
   4. [DtoMapperService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/DtoMapperService)
   5. [TelegramBotContentSaver](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/TelegramBotContentSaver)
   6. [TelegramBotSenderService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/TelegramBotSenderService)
   7. [TelegramBotUpdatesService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/TelegramBotUpdatesService)
   8. [TelegramMapperService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/TelegramMapperService)
   9. [UserService](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/UserService)
2. repository
   1. CallRequestRepository
   2. ChatRepository
   3. RequestVolunteerRepository
   4. UnfinishedRequestRepository
   5. UserRepository
3. listener
   1. [TelegramBotUpdatesListener](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/Listener)
4. model
   1. Command 
5. info
   1. InfoAboutShelter
   2. InfoTakeADog
6. exception
   1. CallRequestNotFoundException
   2. ChatNotFoundException
   3. UserNotFoundException
7. entityDto
   1. CallRequestDto
   2. ChatDto
   3. UserDto
8. entity
   1. CallRequest
   2. Chat
   3. RequestVolunteer
   4. UnfinishedRequestTelegram
   5. User
9. controller
   1. CallRequestController
   2. ChatController
   3. UserController
10. configuration
    1. [TelegramBotConfiguration](https://github.com/SlavZ27/AnimalShelter-MH-4/wiki/Configuration) 
11. AnimalShelter4Application
    

## [1.2.1] The principle of the project.

The basic principle of the project w.e can see
on. ![diagram](./diagram.png)


## [2.1] Listener
### [TelegramBotUpdatesListener]

 <a name="z"></a>

* The class implementing the UpdateListener interface of the Pengrad library
* Class engaged in communicating with Telegram services
* and sending the received list of {@link Update} objects
* to the {@link TelegramBotUpdatesService#processUpdate(Update)} class for processing.
* At the end of the method {@link TelegramBotUpdatesListener#process(List)}, objects are marked as processed, despite possible errors.
  
