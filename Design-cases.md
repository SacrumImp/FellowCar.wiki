## Schedule

**Problem**:

The problem is the representation of different trips using the trip structure, where a user can have several trips to create, modify and get in his timetable. All this, step by step.

**Solution**:

The builder pattern was used for the representation of the trips, since only the details vary.
The composite structural design pattern was used to compose user trips and work with this structure as an individual object. Since there are different types of trips, depending on their details.
Finally, as a behaviour pattern we have the command, since only one instruction is needed to get a trip, one button to add and one button to edit. Moreover, it is suitable for the execution of queued operations, without losing any of the instructions made by the user, since the state will be saved inside the application.

<img width="903" alt="image" src="https://user-images.githubusercontent.com/29941692/208715290-5f0ace68-1cd9-4627-a815-b1410f30ce63.png">
<img width="917" alt="image" src="https://user-images.githubusercontent.com/29941692/208715345-8973a1ab-e1ef-4768-9bf5-831a825cfb94.png">
<img width="932" alt="image" src="https://user-images.githubusercontent.com/29941692/208715407-0d96f5fb-42ff-46ee-aeaa-f52254cb6a25.png">

## Chat

<img width="1006" alt="image" src="https://user-images.githubusercontent.com/29941692/208715103-d75ce4fa-0954-4e50-b923-c07d9761799a.png">
The pattern in this microservice is Builder method. 
Disadvantages are that there are too many compliacations with initialising different subclasses with different constructors and loads of parameters. 

## Users

<img width="842" alt="image" src="https://user-images.githubusercontent.com/29941692/208714971-86af5bf0-33a3-4806-8ccc-dd8858186a4a.png">

Reasoning
- Document verification is a boring and time-consuming task. 
- To speed it up we can introduce as many pre-checks as we can, before passing the document to the agency. So user can immediately get response if something is wrong.
- Chain of Responsibility pattern is my choice for this design case.

## Resource Calculator

<img width="943" alt="image" src="https://user-images.githubusercontent.com/29941692/208714812-e7a0f772-e019-4aed-a185-6b988dd15a67.png">
Services References:
     - https://co2.myclimate.org/en/car_calculators/new       - https://calculator.carbonfootprint.com/calculator.aspx?tab=4