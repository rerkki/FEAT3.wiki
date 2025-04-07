# FEAT Project
The FEAT instrument, used at Kemira Poland, was delivered to Kemira Espoo for upgrades in early 2024. Its old NI datalogger was obsolete. During the upgrade operation, it was noted that the KEM-Kueppers flow meter did not operate properly, i.e. flow and density measurements were totally erratic. Thus it was proposed that the coriolis flow meter would be changed. KEM Kueppers does not provide suitable flow meters any more, and a multi-phase measurement capability is needed. Thus, Emerson (Micro Motion) Elite-series flow meter was the only possible choice, because this is nowadays the only flow meter that has the multi-phase measurement capability. 

The upgrade was started in late 2024 after the arrival of the flow meter.

# Technical Upgrades
During the quote process of the project, there was two options; 1) either to upgrade the original FEAT using as much original components as possible, or 2) to make a total rebuild utilizing only the usable components from the old FEAT. Option 1 was selected. One reason for this was that dismantling the pump/piping system was impossible due to risk of damaging the pump; hydraulic locking glue has been used for sealing the pipes to pump, and detaching the pipes would certainly damage the pump. Another reason for going with the first option was saving money and time.

Because the piping system could not be dismantled, the flow meter could not be installed using weldable pipe connectors. Thus, as shown in Fig. 1, the flow meter had to be installed using tubes, that are made of reinforced silicone rubber. These tubes are of hydraulic grade and withstand high temperatures.

![Figure 1: Installation of flow meter.](https://private-user-images.githubusercontent.com/25122113/430693086-f445a5f1-c517-44ec-81a1-2be3ab0f874b.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5MzI5OTIsIm5iZiI6MTc0MzkzMjY5MiwicGF0aCI6Ii8yNTEyMjExMy80MzA2OTMwODYtZjQ0NWE1ZjEtYzUxNy00NGVjLTgxYTEtMmJlM2FiMGY4NzRiLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDA5NDQ1MlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3ZjUzMjI0MTlmYzI2NmI2MzIyYjZkOTYyYWZiYzIzMmQ1NzBlODk0ZjM3ZGE2MmY0NTk5ZWM4MmMwMDI2OTQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.LSRWnTi4XA9Ks7jgx3twjBnFj18kRm08GL9_I4hGrkA)
Figure 1: Installation of flow meter.


The wiring connector part of the flow meter does not withstand temperatures above 60 C, Emerson strictly warns predisposing the connector part to temperatures above 60 C. Thus, as shown in Fig. 2, a ventilated insulation chamber had to be built around the connector part. With this precaution, the flow meter can be used in temperatures well above 60 C.

![Figure 2: Insulated and ventilated chamber around the connector box.](https://private-user-images.githubusercontent.com/25122113/430693083-2eb064be-952b-43fc-8b8a-177b935d7d39.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5MzMyMjksIm5iZiI6MTc0MzkzMjkyOSwicGF0aCI6Ii8yNTEyMjExMy80MzA2OTMwODMtMmViMDY0YmUtOTUyYi00M2ZjLThiOGEtMTc3YjkzNWQ3ZDM5LmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDA5NDg0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWIwNWQzMjcwMWQzNThmNzA4YjEzNTBmMjIwMWE1YmIxZWMxZTYyNTMzZWZmY2Q0MDU1NWRkNDUzMTcwZmQ0NmEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.2220EG1wuw0VpKvvyD_vOLqh07Sz3MPKYk661C3Go5Q)
Figure 2: Insulated and ventilated chamber around the connector box.

The transmitter of the flow meter was installed into electronics cabinet, as shown in Fig. 3. The transmitter is quite large and heavy, but it fit quite well into the cabinet.

![Figure 3: Transmitter, shunt resistor board and Controllino PLC.](https://private-user-images.githubusercontent.com/25122113/430693085-43db201f-be49-419c-97fa-8bf49a146a6a.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5MzQyMDIsIm5iZiI6MTc0MzkzMzkwMiwicGF0aCI6Ii8yNTEyMjExMy80MzA2OTMwODUtNDNkYjIwMWYtYmU0OS00MTljLTk3ZmEtOGJmNDlhMTQ2YTZhLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDEwMDUwMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTk4MTc0YTgwZjQ3MDQ1NjgwYWI4ZTc0ZTYxNTg1N2U2NWRlNTMyMDZjNzliN2Y3YTI4N2QxMTFiZDFjZGU3ZWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.n0E8lTPtpzBy8S990_79mqV4D410moxO4krsRvt5JlI)
Figure 3: Transmitter, shunt resistor board and Controllino PLC.

The transmitter provides current outputs (4 - 20 mA) for flow, density and temperature, and the current signals have to be converted to voltage signals using a standard 250 Ohm shunt resistors. In addition to shunt resistors, 4.7 kOhm overload resistors were added to protect inputs of the Controllino PLC. To simplify the connections, a simple circuit board was done for shunt & protection resistors. A connection between and output from transmitter to the PLC is shown in Fig. 4.

![Connection between Emerson transmitter and Controllino PLC. Only one connection is shown, all three connections are similar.](https://private-user-images.githubusercontent.com/25122113/430695252-0db0f19e-6489-4a65-b026-8a8e6309b67a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5MzUxNDEsIm5iZiI6MTc0MzkzNDg0MSwicGF0aCI6Ii8yNTEyMjExMy80MzA2OTUyNTItMGRiMGYxOWUtNjQ4OS00YTY1LWIwMjYtOGE4ZTYzMDliNjdhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDEwMjA0MVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc1ODdlOTgzN2UxMzFmODk4YmI4NTJlMmEzYWU2ZTZjZTY3N2JjOTFlMjE4NGQxN2RhNTM1ZDA1YWYyYzY3MGUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.AmfpcbiyiDteWA0CbnvDxkD1_1WL4YRjMF26BKEjXZg)
Figure 4: Connection between Emerson transmitter and Controllino PLC. Only one connection is shown, all three connections are similar.

# Software
Controllino Maxi is used as datalogger. [Technical information can be found from here.](https://www.controllino.com/product-category/controllers/maxi/?gad_source=1&gclid=CjwKCAjwzMi_BhACEiwAX4YZUKSIgfSKijWdWADb60PbhNxr0N7qQHXWo4gpXH9uc8ZZ_oMW5pU7QRoCmbEQAvD_BwE) The code for this PLC, FEAT.ino, is in this repository and can be edited (if necessary) and uploaded to PLC using Arduino IDE.

The code in the PLC performs the tasks of reading the signals from Emerson transmitter and providing them to computer via USB cable as standard JSON messages.

Another code in this repository, flows.json, contains the control processes and user interface for controlling the FEAT. This software has been programmed using [Node Red](https://nodered.org/), which is an open-source tool for programming data/automation processes and user interfaces.

## Software Instructions
### Step 1: open the terminal and start node-red
[Open the terminal,](https://projects.raspberrypi.org/en/projects/raspberry-pi-using/8), type _node-red_ at the cursor, and press enter. Node red starts in a few moments. Do not close the terminal. You can minimize the terminal window and run it in the background, but do not close it.

### Step 2: open the web browser and the user interface
Open the web browser (Chromium). Go to address line and type address _localhost:1880/ui_ and the user interface opens (Fig 5). You can also access the flow editor page in the address _localhost:1880_ (Fig. 6).

![UI](https://private-user-images.githubusercontent.com/25122113/430697538-aab7fbf7-9bd3-4f08-b8da-6e781c596fb9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5Mzc0MjIsIm5iZiI6MTc0MzkzNzEyMiwicGF0aCI6Ii8yNTEyMjExMy80MzA2OTc1MzgtYWFiN2ZiZjctOWJkMy00ZjA4LWI4ZGEtNmU3ODFjNTk2ZmI5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDEwNTg0MlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWVkMWUxZDQ3OTRjZjc4YzU5ZmMzNjUxODk5OTE1ZWExYTg3ZGFiODRmZDc2YmQzMjY2NDQ3NzQ4YmRmNjI1ZDEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.o_0poNZPUxAAdlu8WHPTryfqPCL3WkbyAhKLK1AOlVw)
Figure 5: User interface of FEAT software.

![flows](https://private-user-images.githubusercontent.com/25122113/430697786-95670d0d-293c-458b-b2d8-c37648467d19.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5Mzc2NjMsIm5iZiI6MTc0MzkzNzM2MywicGF0aCI6Ii8yNTEyMjExMy80MzA2OTc3ODYtOTU2NzBkMGQtMjkzYy00NThiLWIyZDgtYzM3NjQ4NDY3ZDE5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDExMDI0M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTEzM2ZkM2NkOTMxYTc4N2E1NWRlOGI1ZGVjY2FkNjdiODgzMDAyOWY2MzhiZTQ1NDNhNTJjN2NlZmJhNTA3ZmQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.osxovdjYR_66NLki_cuAuSV5MgMP1NuUriLh1lz0AFI)
Figure 6: Flow diagram of FEAT software. If necessary, the configuration of data processes and UI features can be modified in this flow view.

The use of the software is straightforward:
* First, ensure that FEAT operates normally.
* In the beginning of experiment with FEAT, use the " DATALOG" toggle button below the "Density" screen to start data logging.
* After the experiment, toggle the button again to stop data logging.
* Data is collected to "FEAT.csv" file. Copy and rename this file, then delete the old file before beginning a new experiment.
* Flow and temperature screens can be accessed through sidebar (Fig. 7).

![sidebar](https://private-user-images.githubusercontent.com/25122113/430698483-43d6f94c-eb2a-4ae9-a7ee-b2820a244644.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDM5MzgzNzcsIm5iZiI6MTc0MzkzODA3NywicGF0aCI6Ii8yNTEyMjExMy80MzA2OTg0ODMtNDNkNmY5NGMtZWIyYS00YWU5LWE3ZWUtYjI4MjBhMjQ0NjQ0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA0MDYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNDA2VDExMTQzN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTAyNWFhYmVjNjQ0OTU5ZTQ4N2I4ZGMzYWE0NGQzZjNiOWQ4NWI4ZmYxOWUzMzcyNDlkNGIxMmU1OWNjNzNlN2ImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.gScy89vmIuEaXVbTbfAN5vz6yGWsiPfT3NtE-EThlE8)

Figure 7: Pull the sidebar down under the "Control" menu to access other measurement screens.




