For all user story requirements, these are the related rationale, estimated work size (WS:1-3) and implementation risk level (low, medium, high).


### **Requests**


**US 01.01.01: As a rider, I want to request rides between two locations.**

Rationale: Riders should be able to request a ride from their location to a destination by entering an address and confirming a payment price.

WS: 2

Risk: low

Status: Complete

**US 01.02.01: As a rider, I want to see current request I have open.**

Rationale: Riders should be able to view their available request while waiting for a driver to accept it.

WS: 1

Risk: low

Status: Complete

**US 01.03.01: As a rider, I want to be notified if my request is accepted.**

Rationale: Riders should get a notification when a driver has accepted their request. They should also get a preview of the driver's profile along with a final prompt to confirm the ride when this happens.

WS: 1

Risk: low

Status: Complete

**US 01.04.01: As a rider, I want to cancel requests.**

Rationale: Riders should be able to cancel their available request while waiting for a driver when a driver has accepted their request, and while the driver is on the way during a confirmed request.

WS: 2

Risk: 1

Status: Complete

**US 01.05.01: As a rider, I want to be able to phone or email the driver who accepted a request.**

Rationale: While viewing a driver's profile, riders should be able to press the driver's phone number/email which will send them to a new activity with the driver's information filled in. To dialpad on pressing the number and create e-mail message on selecting e-mail 

WS: 3

Risk: High 

Status: Not completed

**US 01.06.01: As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more.**

Rationale: Rider should be given an estimate of the trip cost upon selecting destination, and have the option to pay more than the estimate.

WS: 2

Risk: Medium

Status: Not completed

**US 01.07.01: As a rider, I want to confirm the completion of a request and enable payment.**

Rationale: Rider should be able to confirm to the app when a driver has succesfully accepted their ride request and then open the payment feature of the app to pay the driver upon arrival

WS: 1

Risk: low

Status: Complete

**US 01.08.01: As a rider, I want to cancel a ride before the rider picks me up.**

Rationale: Rider should be able to cancel a ride request after a driver has successfully accepted the ride request but before they are picked up by the driver

WS: 2

Risk: medium

Status: Complete

**US 1.10.01: As a rider, I want to see the driver's profile and ratings.**

Rationale: Rider should be able to click on a driver's name or profile picture which brings up driver information (rating, name, address, car type, etc.)

WS: medium

Risk: 2

Status: Not completed

**US 1.11.01: As a rider, I want to rate a driver for his/her service thumbs up or thumbs down.**

Rationale: Rider should have the option to select a thumbs up/ thumbs down which adds/removes a value to the drivers overall rating

WS: medium

Risk: 2

Status: Not completed

### **Status**


**US 02.01.01: As a rider or driver, I want to see the status of a request that I am involved in**

Rationale: Riders should be able to see whether or not a ride request that they have entered is pending, confirmed, cancelled or completed. Similarly, a driver should be able to see what ride requests are pending and whether ride requests that they have accepted are confirmed, cancelled or completed

WS: 3

Risk: high

Status: Not completed

### **User profile**


**US 03.01.01: As a user, I want a profile with a unique username and my contact information.**

Rationale: Riders and Drivers should be able to set up a profile which is indexed by a unique username and it contains their contact information (phone number, email)

WS: 1

Risk: low

Status: Not completed

**US 03.02.01: As a user, I want to edit the contact information in my profile.**

Rationale: Riders and Drivers should be able to go into their profile and update their contact information

WS: 2

Risk: medium

Status: Not completed

**US 03.03.01: As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.**

Rationale: Riders should be able to see the contact information of a driver when they click on the drivers profile. Similarly a driver should be able to see the contact information of a rider when they click on the drivers profile

WS: 2

Risk: medium

Status: Not completed

### **Searching**


**US 04.01.01: As a driver, I want to browse and search for open requests by geo-location.**

Rationale: Drivers, within a certain range of a rider, will be alerted when a rider requests a ride. Drivers that accepts the request will be chosen by the rider. 

WS: 2

Risk: High

Status: Not completed

### **Accepting**


**US 05.01.01: As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.**

Rationale: When a rider requests a ride, drivers that accept the request will be chosen by the rider. Once the driver is chosen, the driver will have to confirm the request and then will be accepting to pick up the rider and the payment method. Once the ride is complete, the payment method used will transfer the money to the driver account. 

WS: 3

Risk: High

Status: Complete

**US 05.02.01: As a driver, I want to view the current active request.**

Rationale: Once a driver accepts a rider request, the driver will be provided details about the rider including name, username, payment type and destination. When the ride is done, the current request will go into history.

WS: 1

Risk: low

**US 05.03.01: As a driver, I want to be notified if my ride offer was accepted.**

Rationale: Once a rider requests a ride, all drivers that accepted the request will be chosen by the rider. When a rider chooses a driver, there will be a notification sent to the driver stating that their offer was accepted. 

WS: 1

Risk: low

Status: Complete


### **Offline behavior**


**US 06.01.01: As a driver, I want to see requests that I already accepted while offline.**

Rationale: Whenever a driver is offline, all requests that was accepted when online will still be available.

WS: 3

Risk: High

Status: Not completed

**US 06.02.01: As a rider, I want to see the current request, even if I am offline.**

Rationale: Whatever the stage (requesting, in progress, etc.) the rider was in prior to going offline, will still show that stage.

WS: 3

Risk: High

Status: Not completed

### **Location**


**US 07.01.01: As a rider, I want to specify a start and end geo-locations on a map for a request.**

Rationale: Similar to US 01.01.01, riders should also be able to select a point on the map view and set it as their start location or destination.

WS: 3

Risk: high

Status: Complete

**US 07.02.01: As a driver, I want to view start and end geo locations on a map for a request.**

Rationale: Drivers should be able to see all available ride start locations with respect to their position on the map view. When a start location is selected, the next view should show the path to the destination, a preview of the rider's profile, and an estimate of the cost.

WS: 3

Risk: high

Status: Complete

### **Payment**


**US 08.01.01: As a rider, I wish to generate a QR-Bucks QR Code for my driver to scan to pay them.**

Rationale: After selecting a payment value to offer, the app should generate a QR code attached to the rider's profile which represents this payment value

WS: 3

Risk: high

Status: Complete

**US 08.02.01: As a driver, I want to scan my rider's QR-Bucks to get paid!**

Rationale: Driver should be able to scan a QR code using their camera that represents a payment value and then this payment value is added to the driver's total and deducted from the driver's total

WS: 3

Risk: high

Status: Not completed