# Qryde
This is an application that allows users to hail rides from drivers, users will pay drivers in a new form of currency known as QR-Bucks

## Glossary 
* **User**: A registered individual that uses the QRyde Application, users sign up for the service with a unique username and a password of their choosing , users are either drivers or riders

* **Profile**: Contains the unique username and contact information for users

* **Driver**: Drivers can search for open ride requests from riders, they can browse from nearby ride requests and accept ride requests that they are willing to fulfill

* **Rider**: Riders are able to request for rides from drivers, they will be to describe the beginning and end of their ride experience and also give a suggested payment for the driver

* **Active Driver**: Drivers that are currently on deployment and looking for rider requests to fill

* **Available Ride**: Rider has created a request with start location, destination, and offer amount. Waiting for a driver to accept the ride.

* **Confirmed Ride**: A ride request that is accepted by an active driver and confirmed by the rider.

* **QRBank**: A database that stores the QRBucks currency, each user has access to their own QRBank wallet which contains their own QRBucks

* **QRBucks**: A new type of currency that integrates QR technology, riders generate the QRBucks from their QRBank and drivers scan the QRCode to get paid

* **Ride Status**: 

Pending corresponds to available requests.

Confirmed corresponds to a ride that a user and driver agreed to, and the driver is on the way.

Cancelled corresponds to a ride request that the user has cancelled and must be deleted.

In progress means that the driver has reached the rider and the rider can no longer cancel the ride.

Completed indicates that the ride has concluded and that payment has taken place and will go into finished ride history.

* **Ride History**: A list that displays the start point and end point of previous rides that the user has participated in, also includes the name of the driver and the amount of QRBucks paid



## License

Copyright 2019 CMPUT301W20T02

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

