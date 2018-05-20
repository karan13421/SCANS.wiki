                                                      SCANS
                             (Switching, Counting, Alerting, Notifying System)

                                                 Karan Rathore
                                   Email Id: karanrathore7777@gmail.com
                                   


ABSTRACT

“SCANS” is a device which is made for solving problems such as power wastage, crowd control, security, public announcement etc. related to events organisation and managing public areas. The device is made such that it can solve all this problems through its functionalities such as switching system that will turn on/off any appliance automatically, give alert system, notifying system and counting system. 

KEYWORDS 

AISwitch mode, count switch mode, notifying mode, alert mode, counter, RFID system

INTRODUCTION 

“SCANS” is a device that consist of functionalities such as switching on/off appliances manually and automatically, Notifying people, Alerting System, Counting people. This all functionalities are needed for successful and efficient organisation of public events and also for managing college or schools labs and classes. 
        The device performs all this work by using its unique feature of differentiating between the person going inside or coming out of any room or passing through any area. Also the device is wireless, portable and can be easily installed anywhere. The device can be controlled through a mobile application called “Controller” which help device to switch between its functionality.

RELATED WORK
 A lot of work is going on in the field of IOT, Image Processing and Machine Learning to manage crowd, to provide security and to reduce waste of power. Many organisations have been successful in achieving all this features using this technologies. But they provide all this things at huge amount of investment and takes years of time to give accurate results. 
  For example technologies such as machine learning requires large amount of data, advanced expensive computers, unpredictable and detection of errors is difficult. Similarly, Image processing requires expensive computational resources, much time to process image and can be biased.
The “SCANS” overcomes all this disadvantages by its low cost, low power consumption, portability, accuracy and easy installation.

PROPOSED METHODOLOGY
The main algorithm that helps in achieving this all functionalities such as Switching, Counting, and Notifying is called AISwitch. 
Algorithm:
void AISwitch()
{ 
     detect1= getValueFromSonar1();      //will giving value through sonar1

     detect2=getValueFromSonar2();       //will giving value through sonar2

      if((detect1<40)&&(detect2>200))
              count++;                 
      else
      if((detect1>200)&&(detect2<40))
      count--;     
     
}
The following algorithm have the integer type variable “count” whose value increase as per person enters in a room and decrement per person when the person goes out of a room. This function is used for all the functionalities. The switching system, counter system, and Notifying system are completely dependent on this algorithm.


Design:
 

 The “SCANS” consist of two detection module, a slave relay system and an android application. The android application will instruct the master microcontroller to switch between its different functionalities. The detection modules comprises of two sonar sensors in each of the module and a master microcontroller. The detection modules communicates with the relay system and android app through Bluetooth. The detection module will count the number of people entering in or going out. 
        In response to the results from detection module, the master microcontroller in switching mode will instruct the slave relay system. The slave relay system will switch on/off appliances. The Switch mode consist of two modes – AISwitch mode and Count Switch mode. In AISwitch mode the device will count the number of people entering in lab and will switch on a computer per person. In count switch mode the device will switch on appliances when someone enter in room and will count the number of person entering in and when the same number of people goes out it will switch off all the appliances. 
         In counting mode, the master microcontroller will send data to android app and user can see the total number of person in a room and get alert message when limit exceed. In alert mode, the master microcontroller will send alert message in user mobile when someone enter in restricted area. While in notifying mode, the master microcontroller will use speaker to convey information.
                                                                               
                 
Conclusion 

The SCANS solves all the main problems related to organisation and management of events and labs. Due to device is wireless, have small size, low cost ,low power consumption and easy installation the device can be affordable to an organisation. The device also have good life time and can work continuously for hours. The only limitation is that the device is not capable of identifying or differentiating between people. This problem can be solved by adding RFID technology with the device and this is underdevelopment. 

References:- 
https://blog.gengo.com/machine-learning-drawbacks
https://fedtechmagazine.com/article/2013/11/4-limitations-facial-recognition-technology
https://www.technologyreview.com/s/601786/are-face-recognition-systems-accurate-depends-on-your-race
