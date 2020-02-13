For all user story requirements, these are the related rationale/logistics(L:), estimated work size(W:1-5) and implementation risk level (R: low, medium, high)


### **Requests**


**US 01.01.01: As a rider, I want to request rides between two locations.**

**US 01.02.01: As a rider, I want to see current request I have open.**

L: Display to rider on button press the _AvailableRide_ from _AvailableRideArray_, status will be 'pending'(waiting for driver to accept)

W: 2

R: low

**US 01.03.01: As a rider, I want to be notified if my request is accepted.**

L: Display to rider the driver's profile information  from _QRydeUser_ and rating from _Driver_, and prompt rider to confirm the driver's offer.

W: 2

R: low

**US 01.04.01: As a rider, I want to cancel requests.**

L: Set status of _AvailableRide_ to 'cancelled' on button press, delete _AvailableRide_ from _AvailableRideArray_.

W: 1

R: low

**US 01.05.01: As a rider, I want to be able to phone or email the driver who accepted a request.**

L: Pressing driver's email/number from driver profile view will open up phone dialpad/send email popup?

W: ??

R: ??

**US 01.06.01: As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more.**

L: Get distance from _RequestRideActivity_ to estimate cost and let rider overwrite the estimated cost with an offer > estimated cost

W: ??

R: ??

**US 01.07.01: As a rider, I want to confirm the completion of a request and enable payment.**

**US 01.08.01: As a rider, I want to cancel a ride before the rider picks me up.**

**US 1.10.01: As a rider, I want to see the driver's profile and ratings.**

**US 1.11.01: As a rider, I want to rate a driver for his/her service thumbs up or thumbs down.**


### **Status**


**US 02.01.01: As a rider or driver, I want to see the status of a request that I am involved in**


### **User profile**


US 03.01.01: As a user, I want a profile with a unique username and my contact information.

US 03.02.01: As a user, I want to edit the contact information in my profile.

US 03.03.01: As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.


**Searching**


US 04.01.01: As a driver, I want to browse and search for open requests by geo-location.


**Accepting**


US 05.01.01: As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

US 05.02.01: As a driver, I want to view the current active request.

US 05.03.01: As a driver, I want to be notified if my ride offer was accepted.


**Offline behavior**


**US 06.01.01: As a driver, I want to see requests that I already accepted while offline.**

L:

W:

R: high

**US 06.02.01: As a rider, I want to see the current request, even if I am offline.**

L:

W:

R: high


### **Location**


**US 07.01.01: As a rider, I want to specify a start and end geo locations on a map for a request.**

**US 07.02.01: As a driver, I want to view start and end geo locations on a map for a request.**

L: Display to driver from _AvailableRideArray_ all start locations on map and then show _AvailableRide_ start->destination with path upon selecting. The driver can go back to viewing all available rides if doesn't accept the request.

W: 4

R: medium


### **Payment**


**US 08.01.01: As a rider I wish to generate a QR-Bucks QR Code for my driver to scan to pay them.**

**US 08.02.01: As a driver I want to scan my rider's QR-Bucks to get paid!**