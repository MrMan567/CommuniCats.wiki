# Introduction

CommuniCats is an IPC (Inter Process Communication) framework. This lets two processes running in parallel to share data with each other. Here, there is a short guide on the basics of using CommuniCats and a usage manual explaining in detail how to use each of the functions.

## Using CommuniCats

This is a short guide on setting up and using CommuniCats. Here you will find basics on how to set it up and use the communication features.

### Creating the CSV file
CommuniCats uses a CSV file to transmit data. There are a few steps to set this file up.

1. Create a CSV file. You can name it anything, but for the purpose of this tutorial, I will name it `master.csv`
2. In the CSV, write the header `address,data`. Use COMMAS to separate the values. It is NOT a Semicolon-Separated-Values file, it is a Comma-Separated-Values file!
3. Add a single blank line below the header. Without this, the file will be written to incorrectly.


### How to use the Receiver
Now that you have your CSV file, next make a Python file. The name does not matter, so I will name it `learnCommuniCats.py`. CommuniCats comes with two classes, Sender and Receiver. The Sender handles writing to the CSV file, and the Receiver handles reading the CSV. We`ll start with a Receiver. They have 3 parameters:

* `address`, which is a string that this Receiver checks for in the CSV file.
* `masterFile`, which is a string that contains the path to the file that this Receiver scans.
* and `interval`, which is the interval at which this Receiver checks the master file.

We will create a Receiver  named `myReceiver` with this code:

`myReceiver = Receiver(address, masterFile, interval)`.

Interval is optional and has a default of `5` Once we create our Receiver, it will begin scanning `master.csv` in the `address` column for their address. To access this data, we will use the `wait()` function. This waits for the Receiver to find new data in the CSV, and return the data. Note that it only returns when the file CHANGES, not just the current data. 

Try this program out:

`myReceiver = Receiver("myAddress", "master.csv")`

`print(myReceiver.wait())`

Next, put this data in the `master.csv` file:

`myAddress,'Hello World!'`

In your python file, you should have the output `Hello World!`. If you don't, just wait a little. It might not have updated yet! This works because myReceiver has the `"myAddress"` address locked in it, and we put into the `address` column `"myAddress"`. Next. the Receiver checks the `data` column for the data tied to the address, and takes that into the program. The `wait()` function detects a change in the stored data and outputs the new data to the print statement.

### How to use the Sender
We didn't talk about the other half of CommuniCats yet, the Sender. We will now, though. The Sender's job is to write data to the master CSV file. It has 2 parameters:

* `masterFile`, which is the default file this Sender should write to.
* and `address`, which is the address that this Sender should always send to.

The `address` parameter is optional. if you don't include it, then you can send to any other process (This is called a "**Wildcard Sender**"). Let's create a Sender object called `mySender`:

`mySender = Sender("master.csv")`

and create code to send some data to `myReceiver`:

`mySender.send("Hello!", "myAddress")`

The `send()` function writes data to the master file. It has 3 parameters:

* `data`, which is the information to send. To send multiple pieces of data, use a tuple instead of a string.
* `address`, which is only required when your Sender is a Wildcard.
* and `masterFile`, which defaults to the `self.masterFile` but when a parameter is provided it sends to that file instead.

When we run our code (Make sure the Sender comes BEFORE the `wait()` function call) it should output "Hello!" This because `mySender` writes `"Hello"` tied to the address `myAddress` to the master file, which our Receiver picks up and prints out.

### Making Requests
In CommuniCats, whenever we send something with a Sender, the address, data pair is called an **Offer**. An offer is anything that a Receiver can pick up. A **Request** is a way for a process to "ask" for data from another process. This is very easy to do, just create a Sender that sends an offer to the process we are asking for data from. Then on the other process, when that data is received, send the requested data back to the original process.
