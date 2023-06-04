1. Motivation

Part of the Industry 4.0 Enabling Technology (I4ET) course is development of a smart contract that
is connected to the main project. The smart contract has been written based on Ethereum 
environment, using Solidity. As the main project of Team Hydra is fulfilling task to search, scan and
retrieve information of underwater mines by using a vessel, this contract focuses on collection of 
mine detection data that can be stored within blockchain in a secure way.

2. Case

Mine detection plays a crucial role in maintaining safe navigation and operations of sea vessels. 
Main I4ET project is done to provide a basic framework for a system used to identify underwater 
mines. A smart contract is investigated as a potential tool to improve the system with unique 
features of blockchain environment.

3. Users

This smart contract operates on the basis of two parties being involved. The first party is
responsible for the mine detection system, either automated system or the operator managing it.
The second party is uses collected data, which could be represented by centralized command or
analysis center responsible for viewing the data. For security, the smart contract has been
implemented with role-based access control. Only a pre-specified address (the mine detection
system) can add mine detection events to the contract, and only another pre-specified address
(the data viewer) can retrieve these events.

4. Implementation

This smart contract has been written in the Solidity programming language that runs on the 
Ethereum Virtual Machine. To compile the code Remix IDE has been used, and the code has been
run on the JavaScript VM(London) environment.
The contract is designed to store and retrieve mine detection events securely. It ensures that only 
authorized addresses can perform specific operations. In terms of security, the contract uses 
modifiers for access control and employs checks for data validation to prevent misuse. 
The Solidity code can be found in main directory of Github Project.

5. Structure

5.1 Struct

The MineEventData struct is a fundamental part of this contract. It's designed to encapsulate all 
the details relevant to a mine detection event. The struct has five fields:

 eventId: A uint acting as the unique identifier for each event. This helps in maintaining the 
uniqueness of each recorded mine detection event. Assigned automatically, starting from 1.

 gpsPosition: A string that holds the GPS coordinates where the event occurred. This 
geographical information is crucial for the tracking and handling of detected mines. In this 
iteration of the code it is inputted manually, with the goal to automate retrieval of the 
position from a navigation unit in future.

 timestamp: A uint representing the time when the event was logged, leveraging the 
Ethereum block timestamp.

 depth: Another uint which records the distance from ship to the mine when it is detected. 
This provides crucial information that can influence the approach and tools used for mine 
removal. Also manually inputted, with the automation goal.

 isMine: A bool that flags whether a mine was detected or not. Decided by designated user, 
monitoring the system. This could be useful for statistical analyses of false-positive rates, 
among other things.

5.2 State Variables

Several state variables are declared:
 mineDetectionAdder: A hardcoded Ethereum address authorized to add new mine detection
events to the contract.
 mineDetectionViewer: A hardcoded Ethereum address authorized to view the data stored in
the contract.
 mineEventLog: A private mapping that uses the eventId as the key and MineEventData as 
the value. It's the main storage structure for all logged events.
 eventIdCounter: A counter used to generate unique event IDs.

5.3 Events

The contract emits a single event, MineEventLogged, whenever a new mine detection event is 
logged. This event's parameters mirror those of the MineEventData struct and serve to store the 
added data of a new event in the blockchain.

5.4 Modifiers

There are two function modifiers defined to enforce role-based access control:
 onlyAdder: This restricts a function's usage to the account at the mineDetectionAdder
address.
 onlyViewer: This restricts a function's usage to the account at the mineDetectionViewer
address.

5.5 Constructor

The constructor function is simple; it initializes eventIdCounter to 1. By doing so, it sets up a 
system where each subsequent mine event logged will have a unique identifier.

5.6 Functions

recordMineEvent:
This function allows the adder to record a mine detection event. It's public but restricted by the 
onlyAdder modifier, meaning only the mineDetectionAdder account can call it. This function 
accepts three parameters: _gpsPosition (string), _depth (uint), and _isMine (bool).
Inside this function, there are a couple of require statements to validate the inputs. First, it checks 
that the GPS position is not an empty string, and second, that the depth is greater than zero. If 
either check fails, the function will revert and no further execution will occur.
If the checks pass, a new event ID is generated by incrementing eventIdCounter. A new 
MineEventData struct is then created using the function inputs and the current block timestamp, 
and is stored in the mineEventLog mapping.
Finally, the function emits the MineEventLogged event with the newly recorded event's data as the
parameters.

retrieveMineEvent:
This function allows the mineDetectionViewer account to retrieve information about a specific mine
detection event. It's a view function (meaning it doesn't modify state) and is restricted by the 
onlyViewer modifier.
This function takes in one parameter, _eventId (uint), and checks that an event with this ID exists 
in mineEventLog by verifying that the timestamp isn't zero. If the check fails, the function reverts.
If the check passes, the function retrieves the MineEventData struct for that event ID from 
mineEventLog and returns the data fields from the struct.

6. Conclusion

The advent of blockchain signifies a revolutionary shift in technology. The application of smart 
contracts obviates the need for intermediaries, augments trust and security, and expedites a 
multitude of processes. The technology is found to be suitable for the variety of different 
applications.
While the current iteration of the developed I4ET Solidity code performs as expected, there's 
potential for further enhancement to handle more complex tasks, like allowing multiple adders or 
viewers, or updating the adder or viewer address.
It currently allows for only one adder and one viewer. For more complex use cases where multiple 
adders or viewers are needed, additional modifications would be required. However, further 
measures such as events for failed transactions and additional security audits are recommended 
to ensure the contract's robustness and safety. Lastly, the contract does not appear to have any 
mechanisms to change the mineDetectionAdder and mineDetectionViewer addresses. For the 
contract to maintain long-term utility and flexibility, the ability to update these addresses may be a 
worthwhile feature to add.
