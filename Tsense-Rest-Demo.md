# About the Tsense REST API
The Tsense REST API is a RESTful API that allows you to access the Tsense data in JSON format.<br>
You can use the API to access the Tsense data in your own applications, to create your own visualizations, or to build your own tools.

In this tutorial, we will use a Python library called [requests](https://requests.readthedocs.io/en/master/) to access the API , and we will use a demo account to access the API.<br>
The demo account has the following credentials:<br>
* **Username:** demo<br>
* **Password:** 12345678<br>

**At the end of each sub-topic, we will see how to use the above command from within the unique application**
> NOTE: It may be different session token bacause it was taken from different days.


## Getting started
First, we need to import the requests library and define the API URL.<br>
The API URL is: https://services.triple-sense.com:7455/tsense-rest/

```python
import requests
API_URL = "https://services.triple-sense.com:7455/tsense-rest/"
```
<!-- Login -->
<details>
  <summary> <h2> Authentication </h2></summary>

  To access the API, we need to authenticate using the demo account credentials.<br>
  To do this, we need to send a POST request to the login endpoint with the username and password as parameters (data).<br>
  ```python
  response = requests.post(API_URL + "login/", data={"username": "demo", "password": "12345678"})
  # The full request is: https://services.triple-sense.com:7455/tsense-rest/login/?username=demo&password=12345678
  ```
  The response is a JSON object that contains the authentication token.<br>
  ```json
  {
    "success": true,
    "username": "demo",
    "fullname": "te demo",
    "session": "f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239",
    "role": "COMPANY_ADMIN",
    "readOnly": true,
    "timezone": "Israel",
    "companyID": "a2d451a3-1bc1-11e8-bb7e-002590a8d6d3",
    "companyName": "Demo",
    "customerID": "280f7ae1-adfa-11ea-9d47-002590a8d6d3",
    "customerName": "C1"
  }
  ```
  <details>
    <summary><b>JSON details</b></summary>
    <br>

  - `success`: Indicates the success of the operation.

  - `username`: The username associated with the user.

  - `fullname`: The full name associated with the user.

  - `session`: A long alphanumeric string representing a session token.

  - `role`: The role of the user.

  - `readOnly`: Indicates if the user has read-only access.

  - `timezone`: The timezone of the user from Tsense settings.

  - `companyID`: A unique identifier for the user's associated company.

  - `companyName`: The name of the user's associated company.

  - `customerID`: A unique identifier for the user's associated customer.

  - `customerName`: The name of the user's associated customer.

  </details><br>

  > Note that this is a readonly account.
  <br>
  We need to save the token in a variable to use it in the next requests.<br>

  ```python
  token = response.json()["token"]
  ```
  <br>
  If the credentials are incorrect, the response will be an error message.<br>

  ```json
  {
    "success": false,
    "error": "Invalid user/password",
    "readOnly": false
  }
  ```
  <br>
  <b>To do this on the app</b>, enter the username and password in the relevant fields and click on the "Login" button.<br><br>

  ![App Login](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/login.png)
  <br>

</details>

<!-- companiesRequest -->
<details>
<summary> <h2> Requesting the companies list </h2></summary>

- First lets define what is a company in Tsense.<br>
- Tsense system structure allows a hierarchical structure of parent \ child companies. Each company is logically assigned to all gas stations (controllers), customers - vehicles \ refueling, users, fuel types, prices, reports, alerts etc.<br>
It aggregates all its customers. The forecourt controller will block any possibility of defining a duplicate license number \ internal code \ device code.<br><br>

To get the companies list, we need to send a GET request to the companies endpoint with the session token as a parameter.<br>

```python
response = requests.get(API_URL + "company/", params={"session_token": token})
# The full request is: https://services.triple-sense.com:7455/tsense-rest/company/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239
```
The response is a JSON object that contains the companies list.<br>
```json
[
  {
    "name": "Demo",
    "address": "\u05e9\u05d3\u05e8\u05d5\u05ea \u05d4\u05e8\u05db\u05e1 13, \u05d1\u05e0\u05d9\u05d9\u05df \u05d0\u05f3 \u05e7\u05d5\u05de\u05d4 3",
    "zip": "7172400",
    "city": "\u05de\u05d5\u05d3\u05d9\u05e2\u05d9\u05df \u05de\u05db\u05d1\u05d9\u05dd \u05e8\u05e2\u05d5\u05ea",
    "timezone": "Israel",
    "registrationNo": "514403856",
    "vatno": "5521114444z",
    "id": "a2d451a3-1bc1-11e8-bb7e-002590a8d6d3"
  }
]
```
<details>
  <summary><b>JSON details</b></summary>
  <br>

- `name`: Name of the company

- `address`: The address of the company. <!--note that this case is hebrew --> 
> Note: The address is in Hebrew and is translated to "13 HaRakevet Street, Benyamin 3, Modi'in-Maccabim-Re'ut."
- `zip`: ZIP code for the company's location.

- `city`: The city where the company is located.
> Note: The value is in Hebrew and translates to "Modi'in-Maccabim-Re'ut."

- `timezone`: Company timezone from Tsense settings.

- `registrationNo`: Registration number for the company (Company ID).

- `vatno`: The VAT (Value Added Tax) number for the company.

- `id`: This is a unique identifier for the company in the format of a UUID (Universally Unique Identifier), which is "a2d451a3-1bc1-11e8-bb7e-002590a8d6d3."

</details>
<br>
<b>To do this on the app</b>, click on the "Companies" button (1).<br>
After that, a list of companies will appear (2), and the chosen company will appear in it's place (3) .<br><br>

![App Companies](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/companies.jpg)

</details>

<!-- stationsRequest -->
<details>
<summary> <h2> Requesting the station details </h2></summary>

- First lets define what is a station in Tsense.<br>
- Tsense station is a logical entity that represents a gas station. The station is defined in the Tsense app and is associated with a controller device.<br><br>
To get the stations list, we need to send a GET request to the stations endpoint with the session token and company ID as a parameters.<br>

```python
response = requests.get(API_URL + "stations/", params={"session_token": token, "company": company_id})
# The full request is: https://services.triple-sense.com:7455/tsense-rest/stations/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3
```
The response is a JSON object that contains the stations list.<br>
```json
[
  {
    "deviceId": "29004D000C51383332353732",
    "name": "\u05de\u05d6\u05d5\u05d5\u05d3\u05d4 GP6",
    "id": "b87de209-e18e-11ed-89eb-0251a4f17923",
    "stationID": "1633",
    "installDate": 1682985600000,
    "numberPumps": 0,
    "installDates": "2023-05-02 00:00:00",
    "gasStationUuid": "6973247240-8230982531-1611"
  }
]
```
<details>
  <summary><b>JSON details</b></summary>
  <br>
    
  - `deviceId`: The device ID represents the controller device ID attached to the gas station.

  - `name`: The name field contains the name of the gas station.
  > Note: The value is in Hebrew and translates to "Mazuz GP6."

  - `id`: This field is a system-unique internal gas station ID.

  - `stationID`: The Station ID entered in the TSense App for identifying the gas station.

  - `installDate`: The installDate field represents the Unix timestamp of the installation date, indicating when the device or station was installed.

  - `installDates`: The installDates field contains the human-readable date and time of installation, such as "2023-05-02 00:00:00."

  - `numberOfPumps`: The number of pumps associated with the gas station, as defined in the TSense app.

  - `gasStationUuid`: This field is another system-unique internal station ID, included for different client requirements.

</details>
<br>
<b>To do this on the app</b>, click on the "Stations" button (1).<br>
After that, a list of stations will appear (2), and the chosen station will appear in it's place (3) .<br><br>

![App Stations](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/stations.jpg)

</details>

<!-- customersRequest -->
<details>
<summary> <h2> Requesting the customer details </h2></summary>

- First lets define what is a customer in Tsense.<br>
- A customer is a financial entity that aggregates all the refueling authorizations in the company.<br>
Each customer will be defined with a unique set of parameters that includes refueling permissions, fuel types, obligatory daily / weekly, refueling lists, refueling lists, departments, branches, etc.<br>
A customer can be assigned to a list of selected stations to limit operational activity.<br>
The Tsense software will allow centralized management of all stations in the company.<br><br>


To get the customers list, we need to send a GET request to the customers endpoint with the session token and company ID as a parameters.<br>

```python
response = requests.get(API_URL + "customers/", params={"session_token": session, "company": company_id})
# The full request is: https://services.triple-sense.com:7455/tsense-rest/customers/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3
```
The response is a JSON object that contains the customers list.<br>
```json
[
  {
    "id": "51e1a0b4-c25a-11e7-a55e-002590a8d6d3",
    "name": "Demo Customer",
    "billingAccount": "17",
    "active": true
  }
]
```

<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `id`: System-unique internal customer ID.

  - `name`: Customer name.

  - `billingAccount`: Customer billing account.

  - `active`: Indicates if the customer is active.

</details>

<br>
<b>To do this on the app</b> ,first make sure that a company is selected,than click on the "Customers" button (1).<br>
After that, a list of customers will appear (2).<br>
To select a customer for further actions, click on the customer from the list.<br>
After that, the chosen customer will appear in it's place (3).<br><br>

![App Customers](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/customer.png)

</details>

<!-- tranactionForCompany -->
<details>
<summary> <h2> Requesting the transactions list for a company </h2></summary>

To get the transactions list for a company, we need to send a GET request to the transactions endpoint with the session token, company ID,start date, end date and if to include empty transactions as parameters.<br>

```python
params = {
    "session_token": token,
    "company": company_id,
    "from": start_date, #YYYYMMDDHHMMSS
    "to": end_date, #YYYYMMDDHHMMSS
}

if include_empty:
    params["includeEmpty"] = True #True or blank

response = requests.get(API_URL + "alltransactions/", params=params)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/alltransactions/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3&from=20231101000000&to=20231101235959&includeEmpty=True
```
The response is a JSON object that contains the transactions list.<br>
```json
[
  {
    "id": "56a6fdcf-c25a-11e7-a55e-002590a8d6d3",
    "name": "GPN6-IQ-TCS3000",
    "stationID": "91230301",
    "transactions": 
    [
      {
        "id": 17740161,
        "fuelTotalInt": 0,
        "fuelValue1": 23.2,
        "priorDiffServer": 0.0,
        "priorDiffServerTotalizer": -0.23199999999999998,
        "clock": 1698850724000,
        "created": 1698850727000,
        "clocks": "2023-11-01 14:58:44",
        "createds": "2023-11-01 14:58:47",
        "companyName": "Demo",
        "customerName": "Demo Customer",
        "customerId": "51e1a0b4-c25a-11e7-a55e-002590a8d6d3",
        "customerBillingAccount": "17",
        "deviceId": "530037001451383337393036",
        "deviceUuid": "1669214820-1061055822-1439",
        "ewIndicator": "",
        "externalBattery": "0",
        "fuelData1": 2320,
        "fuelData2": 0,
        "fuelTotal": 32880570,
        "gasStationUuid": "6973247240-8230982531-330",
        "gpslat": 0,
        "gpslatStr": "",
        "gpslng": 0,
        "gpslngStr": "",
        "groupName": "Demo",
        "mode": 0,
        "nsIndicator": "",
        "tagId": "000023D45B90",
        "tankCapacity": 1000,
        "tankCurrentValue": 0,
        "tankStatus": 0.0,
        "tankVolume": 0.0,
        "vehicleId": "000000998",
        "vehicleName": "998",
        "vehicleUuid": "7333879351-9604738233-998",
        "vin": "998",
        "tagType": "VU",
        "relatedTo": "V",
        "attendedUuid": "",
        "price": 4.5,
        "totalAmount": 104.39999999999999,
        "departmentName": "998",
        "gasStationName": "GPN6-IQ-TCS3000",
        "vDepartmentName": "998",
        "levelSensor": 0.0,
        "branchName": "",
        "vehicleBranchName": "",
        "blueMarker": "",
        "redMarker": "",
        "pumpNo": 1,
        "transactionID": 60533900,
        "changeCounter": 0,
        "gasStationID": "91230301",
        "difference": 0.0,
        "nozzle": 1
      }
    ]
  }
]
```
<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `id`:System-unique internal gas station ID.

  - `name`: Station name.

  - `stationID`: Station ID entered in the TSense App for identifying the gas station.

  - `transactions`: The transactions list.

  <details>
  <summary><b> Transactions list details</b></summary>
  <br>

- `id`: Unique transaction ID
- `fuelTotalInt`: Pump totalizer value - sum of all transactions
- `fuelValue1`: Transaction fuel value in liters
- `priorDiffServer`: Difference of fuel value with the previous transaction
- `priorDiffServerTotalizer`: Difference of fuel total with the previous transaction
- `clock`: Transaction date and time (Unix timestamp)
- `created`: When the transaction was received on the server (Unix timestamp)
- `clocks`: Transaction date and time (human-readable)
- `createds`: When the transaction was received on the server (human-readable)
- `companyName`: Company name
- `customerName`: Customer name
- `customerId`: Customer unique ID
- `customerBillingAccount`: Customer billing account
- `deviceId`: Controller Device ID
- `deviceUuid`: Controller unique ID from the system (legacy field)
- `diffEngineHours`: Difference in engine hours from the vehicle
- `diffFuelData2`: Difference in fuel value from the previous transaction based on the level sensor
- `diffOdometr`: Difference in odometer value from the vehicle
- `engineHours`: Vehicle engine hours
- `externalBattery`: External battery value
- `fuelData1`: Fuel data 1 (fuel value received from the controller)
- `fuelData2`: Fuel data 2 (level sensor received from the controller)
- `fuelTotal`: Fuel total (fuel total received from the controller)
- `gasStationUuid`: Gas station unique ID
- `nsIndicator`: GPS NS indicator
- `ewIndicator`: GPS EW indicator
- `gpsAddress`: GPS Address
- `gpsLink`: GPS link
- `gpslat`: GPS latitude
- `gpslatStr`: GPS latitude (in format from the controller)
- `gpslng`: GPS longitude
- `gpslngStr`: GPS longitude (in format from the controller)
- `groupName`: Group name
- `mode`: Mode (from the controller)
- `originalMode`: Original mode (from the controller)
- `odometr`: Odometer from the vehicle
- `receivedDate`: Received date
- `spare`: Not used
- `storageTankUuid`: Storage tank unique ID
- `tagId`: Tag ID
- `tankCapacity`: Tank capacity
- `tankCurrentValue`: Tank current value
- `tankStatus`: Tank status
- `tankVolume`: Tank volume
- `vehicleId`: Unique vehicle ID
- `vehicleName`: Vehicle name
- `vehicleInternalId`: Vehicle internal ID
- `vehicleUuid`: Vehicle unique ID (from the DB)
- `vin`: Vehicle VIN
- `tagType`: Tag type
- `relatedTo`: Tag related to attendance or vehicle
- `firstName`: Attendant's first name
- `lastName`: Attendant's last name
- `attendedUuid`: Attendant's unique ID
- `price`: Fuel price per liter
- `totalAmount`: Total price (price per liter * fuel value 1)
- `departmentName`: Department name
- `gasStationName`: Gas station name
- `vDepartmentName`: Should be ignored
- `aDepartmentName`: Should be ignored
- `levelSensor`: Level sensor value
- `branchName`: Branch name
- `vehicleBranchName`: Branch name from the vehicle
- `blueMarker`: If totalizer difference was more than -2 liters
- `redMarker`: If totalizer difference was more than 2 liters
- `modified`: If the transaction was modified in TSense
- `pumpNo`: Pump number
- `branchCode`: Branch code
- `branchCodeName`: Branch code name
- `transactionID`: Transaction ID (from the controller)
- `changeCounter`: Change counter
- `gasStationID`: Station ID (as defined in TSense)
- `mobileType`: Mobile type (for mobile transactions)
- `mobileGasStationName`: Gas station name (from mobile transactions)
- `mobileGasStationID`: Gas station ID (from mobile transactions)
  
  </details>
</details>

<br>
<b>To do this on the app</b>, first make sure that a company is selected,than if you want to include empty transactions, check the "Include empty transactions" checkbox (1).<br>
After that select dates (2) and click on the "Transactions for company" button (3).<br>
After that, a list a JSON like the above will in the text box (4).<br><br>

![App Transactions for company](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/transaction%20for%20company.png)

</details>

<!-- tranactionForStation -->
<details>
<summary> <h2> Requesting the transactions list for a station </h2></summary>

To get the transactions list for a station, we need to send a GET request to the transactions endpoint with the session token, station ID, start date, end date and if to include empty transactions as parameters.<br>

```python
params = {
    "session_token": token,
    "station": station_id,
    "from": start_date, #YYYYMMDDHHMMSS
    "to": end_date #YYYYMMDDHHMMSS
}

if include_empty:
    params["includeEmpty"] = True #True or blank

response = requests.get(API_URL + "transactions/", params=params)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/transactions/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&station=b87de209-e18e-11ed-89eb-0251a4f17923&from=20231101000000&to=20231101235959&includeEmpty=True
```

The response is a JSON object that contains the transaction list, similar to the one provided earlier, but without the beginning.<br>

```json
[
  {
    "id": 17740161,
    "fuelTotalInt": 0,
    "fuelValue1": 23.2,
    "priorDiffServer": 0.0,
    "priorDiffServerTotalizer": -0.23199999999999998,
    "clock": 1698850724000,
    "created": 1698850727000,
    "clocks": "2023-11-01 14:58:44",
    "createds": "2023-11-01 14:58:47",
    "companyName": "Demo",
    "customerName": "Demo Customer",
    "customerId": "51e1a0b4-c25a-11e7-a55e-002590a8d6d3",
    "customerBillingAccount": "17",
    "deviceId": "530037001451383337393036",
    "deviceUuid": "1669214820-1061055822-1439",
    "ewIndicator": "",
    "externalBattery": "0",
    "fuelData1": 2320,
    "fuelData2": 0,
    "fuelTotal": 32880570,
    "gasStationUuid": "6973247240-8230982531-330",
    "gpslat": 0,
    "gpslatStr": "",
    "gpslng": 0,
    "gpslngStr": "",
    "groupName": "Demo",
    "mode": 0,
    "nsIndicator": "",
    "tagId": "000023D45B90",
    "tankCapacity": 1000,
    "tankCurrentValue": 0,
    "tankStatus": 0.0,
    "tankVolume": 0.0,
    "vehicleId": "000000998",
    "vehicleName": "998",
    "vehicleUuid": "7333879351-9604738233-998",
    "vin": "998",
    "tagType": "VU",
    "relatedTo": "V",
    "attendedUuid": "",
    "price": 4.5,
    "totalAmount": 104.39999999999999,
    "departmentName": "998",
    "gasStationName": "GPN6-IQ-TCS3000",
    "vDepartmentName": "998",
    "levelSensor": 0.0,
    "branchName": "",
    "vehicleBranchName": "",
    "blueMarker": "",
    "redMarker": "",
    "pumpNo": 1,
    "transactionID": 60533900,
    "changeCounter": 0,
    "gasStationID": "91230301",
    "difference": 0.0,
    "nozzle": 1
  }
]
```

  <details>
  <summary><b>JSON details</b></summary>
  <br>

- `id`: Unique transaction ID
- `fuelTotalInt`: Pump totalizer value - sum of all transactions
- `fuelValue1`: Transaction fuel value in liters
- `priorDiffServer`: Difference of fuel value with the previous transaction
- `priorDiffServerTotalizer`: Difference of fuel total with the previous transaction
- `clock`: Transaction date and time (Unix timestamp)
- `created`: When the transaction was received on the server (Unix timestamp)
- `clocks`: Transaction date and time (human-readable)
- `createds`: When the transaction was received on the server (human-readable)
- `companyName`: Company name
- `customerName`: Customer name
- `customerId`: Customer unique ID
- `customerBillingAccount`: Customer billing account
- `deviceId`: Controller Device ID
- `deviceUuid`: Controller unique ID from the system (legacy field)
- `diffEngineHours`: Difference in engine hours from the vehicle
- `diffFuelData2`: Difference in fuel value from the previous transaction based on the level sensor
- `diffOdometr`: Difference in odometer value from the vehicle
- `engineHours`: Vehicle engine hours
- `externalBattery`: External battery value
- `fuelData1`: Fuel data 1 (fuel value received from the controller)
- `fuelData2`: Fuel data 2 (level sensor received from the controller)
- `fuelTotal`: Fuel total (fuel total received from the controller)
- `gasStationUuid`: Gas station unique ID
- `nsIndicator`: GPS NS indicator
- `ewIndicator`: GPS EW indicator
- `gpsAddress`: GPS Address
- `gpsLink`: GPS link
- `gpslat`: GPS latitude
- `gpslatStr`: GPS latitude (in format from the controller)
- `gpslng`: GPS longitude
- `gpslngStr`: GPS longitude (in format from the controller)
- `groupName`: Group name
- `mode`: Mode (from the controller)
- `originalMode`: Original mode (from the controller)
- `odometr`: Odometer from the vehicle
- `receivedDate`: Received date
- `spare`: Not used
- `storageTankUuid`: Storage tank unique ID
- `tagId`: Tag ID
- `tankCapacity`: Tank capacity
- `tankCurrentValue`: Tank current value
- `tankStatus`: Tank status
- `tankVolume`: Tank volume
- `vehicleId`: Unique vehicle ID
- `vehicleName`: Vehicle name
- `vehicleInternalId`: Vehicle internal ID
- `vehicleUuid`: Vehicle unique ID (from the DB)
- `vin`: Vehicle VIN
- `tagType`: Tag type
- `relatedTo`: Tag related to attendance or vehicle
- `firstName`: Attendant's first name
- `lastName`: Attendant's last name
- `attendedUuid`: Attendant's unique ID
- `price`: Fuel price per liter
- `totalAmount`: Total price (price per liter * fuel value 1)
- `departmentName`: Department name
- `gasStationName`: Gas station name
- `vDepartmentName`: Should be ignored
- `aDepartmentName`: Should be ignored
- `levelSensor`: Level sensor value
- `branchName`: Branch name
- `vehicleBranchName`: Branch name from the vehicle
- `blueMarker`: If totalizer difference was more than -2 liters
- `redMarker`: If totalizer difference was more than 2 liters
- `modified`: If the transaction was modified in TSense
- `pumpNo`: Pump number
- `branchCode`: Branch code
- `branchCodeName`: Branch code name
- `transactionID`: Transaction ID (from the controller)
- `changeCounter`: Change counter
- `gasStationID`: Station ID (as defined in TSense)
- `mobileType`: Mobile type (for mobile transactions)
- `mobileGasStationName`: Gas station name (from mobile transactions)
- `mobileGasStationID`: Gas station ID (from mobile transactions)
  
</details>


<br>
<b>To do this on the app</b>, first make sure that a station is selected,than if you want to include empty transactions, check the "Include empty transactions" checkbox (1).<br>
After that select dates (2) and click on the "Transactions for station" button (3).<br>
After that, the data will appear in the designated area (4).<br><br>

![App Transactions for station](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/transaction%20for%20station.png)

</details>

<!-- ActivateCustomer -->
<details>
<summary> <h2> Activate a customer </h2></summary>

To activate a customer, we need to send a POST request to the activate customer endpoint with the session token, customer id and active - "y" as parameters.<br>

```python
response = requests.post(API_URL + "changecustomer/", data={"session_token": token, "customer": customer_id, "active": "y"})
# The full request is: https://services.triple-sense.com:7455/tsense-rest/changecustomer/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&customer=51e1a0b4-c25a-11e7-a55e-002590a8d6d3&active=y
```

The response is a JSON object that contains the success status.<br>

```json
{
  "success": true,
  "count": 11
}
```
<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `success`: Indicates the success of the operation.

  - `count`: The number of stations assigned to this customer

</details>

<br>
<b>To do this on the app</b>, first make sure that a customer is selected,than click on the "Activate customer" button (1).<br>
After that, the customer will be activated and you will see a message (2).<br><br>

![App Activate customer](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/activate.png)

</details>

<!-- DeactivateCustomer -->
<details>
<summary> <h2> Deactivate a customer </h2></summary>

To deactivate a customer, we need to send a POST request to the activate customer endpoint with the session token, customer id and active - "n" as parameters.<br>

```python
response = requests.post(API_URL + "changecustomer/", data={"session_token": token, "customer": customer_id, "active": "n"})
# The full request is: https://services.triple-sense.com:7455/tsense-rest/changecustomer/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&customer=51e1a0b4-c25a-11e7-a55e-002590a8d6d3&active=n
```

The response is a JSON object that contains the success status.<br>

```json
{
  "success": true,
  "count": 11
}
```

<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `success`: Indicates the success of the operation.

  - `count`: The number of stations assigned to this customer

</details>

<br>
<b>To do this on the app</b>, first make sure that a customer is selected,than click on the "Deactivate customer" button (1).<br>
After that, the customer will be deactivated and you will see a message (2).<br><br>

![App Deactivate customer](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/deactivate.jpg)

</details>

<!-- CustomerInfo -->
<details>
<summary> <h2> Requesting customer info </h2></summary>

To get the customer info, we need to send a POST request to the customer info endpoint with the session token and customer id as parameters.<br>

```python
response = requests.post(API_URL + "customerinfo/", data={"session_token": token, "customer": customer_id})
# The full request is: https://services.triple-sense.com:7455/tsense-rest/customerinfo/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&customer=51e1a0b4-c25a-11e7-a55e-002590a8d6d3
```

The response is a JSON object that contains the customer info.<br>

```json
{
  "success": true,
  "uid": "51e1a0b4-c25a-11e7-a55e-002590a8d6d3",
  "name": "Demo Customer",
  "billingAccount": "17",
  "active": false,
  "activeVehicles": 23,
  "inactiveVehicles": 6,
  "activeAttended": 11,
  "inactiveAttended": 2,
  "activeDrivers": 3,
  "inactiveDrivers": 0,
  "vehicleTags": 20,
  "attendedTags": 12,
  "driverTags": 2,
  "newTags": 25,
  "deletedTags": 185,
  "limitTags": 3,
  "updatedTags": 0,
  "newCards": 18,
  "deletedCards": 18,
  "limitCards": 7,
  "updatedCards": 4
}
```

<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `success`: Indicates the success of the operation.

  - `uid`: Customer unique ID.

  - `name`: Customer name.

  - `billingAccount`: Customer billing account.

  - `active`: Indicates if the customer is active.

  - `activeVehicles`: Number of active vehicles.

  - `inactiveVehicles`: Number of inactive vehicles.

  - `activeAttended`: Number of active attended.

  - `inactiveAttended`: Number of inactive attended.

  - `activeDrivers`: Number of active drivers.

  - `inactiveDrivers`: Number of inactive drivers.

  - `vehicleTags`: Number of vehicle tags.

  - `attendedTags`: Number of attended tags.

  - `driverTags`: Number of driver tags.

  - `newTags`: Number of new tags.

  - `deletedTags`: Number of deleted tags.

  - `limitTags`: Number of limit tags.

  - `updatedTags`: Number of updated tags.

  - `newCards`: Number of new cards.

  - `deletedCards`: Number of deleted cards.

  - `limitCards`: Number of limit cards.

  - `updatedCards`: Number of updated cards.

</details>

<br>
<b>To do this on the app</b>, first make sure that a customer is selected,than click on the "Customer info" button (1).<br>
After that, the customer info will appear in the designated area (2).<br><br>

![App Customer info](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/custmer%20info.png)

</details>

<!-- ActivateCustomer(Billing)-->
<details>
<summary> <h2> Activate a customer (Billing) </h2></summary>

To activate a customer (Billing), we need to send a POST request to the activate customer endpoint with the session token, company id, customer id and active - "y" as parameters.<br>

```python
data = {
    "session_token": token,
    "company": company_id,
    "customer": customer_id,
    "active": "y"
}

response = requests.post(API_URL + "changecustomer/", data=data)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/changecustomer/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3&customer=51e1a0b4-c25a-11e7-a55e-002590a8d6d3&active=y
```

The response is a JSON object that contains the success status.<br>

```json
{
  "success": true,
  "count": 11
}
```

<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `success`: Indicates the success of the operation.

  - `count`: The number of stations assigned to this customer

</details>

<br>
<b>To do this on the app</b>, first make sure that a customer is selected,than click on the "Activate customer (Billing)" button (1).<br>
After that, the customer will be activated and you will see a message (2).<br><br>

![App Activate customer (Billing)](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/activate_bil.png)

</details>

<!-- DeactivateCustomer(Billing) -->
<details>
<summary> <h2> Deactivate a customer (Billing) </h2></summary>

To deactivate a customer (Billing), we need to send a POST request to the activate customer endpoint with the session token, company id, customer id and active - "n" as parameters.<br>

```python
data = {
    "session_token": token,
    "company": company_id,
    "customer": customer_id,
    "active": "n"
}

response = requests.post(API_URL + "changecustomer/", data=data)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/changecustomer/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3&customer=51e1a0b4-c25a-11e7-a55e-002590a8d6d3&active=n
```

The response is a JSON object that contains the success status.<br>

```json
{
  "success": true,
  "count": 11
}
```

<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `success`: Indicates the success of the operation.

  - `count`: The number of stations assigned to this customer

</details>

<br>
<b>To do this on the app</b>, first make sure that a customer is selected,than click on the "Deactivate customer (Billing)" button (1).<br>
After that, the customer will be deactivated and you will see a message (2).<br><br>

![App Deactivate customer (Billing)](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/deactivate_bil.png)

</details>

<!-- CustomerInfo(Billing) -->

<details>
<summary> <h2> Requesting customer info (Billing) </h2></summary>

To get the customer info (Billing), we need to send a POST request to the customer info endpoint with the session token, company id and customer id as parameters.<br>

```python
data = {
    "session_token": token,
    "company": company_id,
    "customer": customer_id
}

response = requests.post(API_URL + "customerinfo/", data=data)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/customerinfo/?session_token=f67ccb65-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3&customer=51e1a0b4-c25a-11e7-a55e-002590a8d6d3
```

The response is a JSON object that contains the customer info.<br>

```json
{
  "success": true,
  "uid": "51e1a0b4-c25a-11e7-a55e-002590a8d6d3",
  "name": "Demo Customer",
  "billingAccount": "17",
  "active": true,
  "activeVehicles": 23,
  "inactiveVehicles": 6,
  "activeAttended": 11,
  "inactiveAttended": 2,
  "activeDrivers": 3,
  "inactiveDrivers": 0,
  "vehicleTags": 20,
  "attendedTags": 12,
  "driverTags": 2,
  "newTags": 95,
  "deletedTags": 148,
  "limitTags": 40,
  "updatedTags": 93,
  "newCards": 82,
  "deletedCards": 6,
  "limitCards": 7,
  "updatedCards": 34
}
```

<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `success`: Indicates the success of the operation.

  - `uid`: Customer unique ID.

  - `name`: Customer name.

  - `billingAccount`: Customer billing account.

  - `active`: Indicates if the customer is active.

  - `activeVehicles`: Number of active vehicles.

  - `inactiveVehicles`: Number of inactive vehicles.

  - `activeAttended`: Number of active attended.

  - `inactiveAttended`: Number of inactive attended.

  - `activeDrivers`: Number of active drivers.

  - `inactiveDrivers`: Number of inactive drivers.

  - `vehicleTags`: Number of vehicle tags.

  - `attendedTags`: Number of attended tags.

  - `driverTags`: Number of driver tags.

  - `newTags`: Number of new tags.

  - `deletedTags`: Number of deleted tags.

  - `limitTags`: Number of limit tags.

  - `updatedTags`: Number of updated tags.

  - `newCards`: Number of new cards.

  - `deletedCards`: Number of deleted cards.

  - `limitCards`: Number of limit cards.

  - `updatedCards`: Number of updated cards.

</details>

<br>
<b>To do this on the app</b>, first make sure that a customer is selected,than click on the "Customer info" button (1).<br>
After that, the customer info will appear in the designated area (2).<br><br>

![App Customer info (Billing)](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/customer%20infi_bil.png)

</details>

<!-- Requesting deliveries for company -->
<details>
<summary> <h2> Requesting deliveries for company </h2></summary>

To get the deliveries for company, we need to send a GET request to the deliveries endpoint with the session token, company id, start date and end date as parameters.<br>

```python

params = {
    "session_token": token,
    "company": company_id,
    "from": start_date, #YYYYMMDDHHMMSS
    "to": end_date #YYYYMMDDHHMMSS
}

response = requests.get(API_URL + "deliveries/", params=params)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/deliveries/?session_token=0f7b3b4e-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3&from=20231101000000&to=20231101235959
```

The response is a JSON object that contains the deliveries list.<br>
```json
[
  {
    "id": 69255,
    "gasStationUID": "56a11367-c25a-11e7-a55e-002590a8d6d3",
    "gasStationName": "CPU - Terminal",
    "gasStationdID": "003",
    "created": 1656545498000,
    "clock": 1656545498000,
    "totalRefuel": 100,
    "invoiceNo": "123",
    "invoiceDate": "2022-06-29 22:31:15",
    "invoiceAmount": 100.0,
    "description": ""
  }
]
```
<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `id`: Unique delivery ID.

  - `gasStationUID`: Gas station unique ID.

  - `gasStationName`: Gas station name.

  - `gasStationdID`: Gas station ID.

  - `created`: When the delivery was created (Unix timestamp).

  - `clock`: When the delivery was created (Unix timestamp).

  - `totalRefuel`: Total refuel.

  - `invoiceNo`: Invoice number.

  - `invoiceDate`: Invoice date.

  - `invoiceAmount`: Invoice amount.

  - `description`: Description.

</details>

<br>
<b>To do this on the app</b>, first make sure that a company is selected,than select dates (1) and click on the "Get deliveries" button (2).<br>
After that, the deliveries list will appear in the designated area (3).<br><br>

![App Deliveries for company](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/Get_Deliveries.png)
</details>

<!-- Requesting invoices for company -->
<details>
<summary> <h2> Requesting invoices for company </h2></summary>
Automatic invoices are generated for each refueling transaction - <b> NOT IN USE </b>.

To get the invoices for company, we need to send a GET request to the invoices endpoint with the session token, company id, start date and end date as parameters.<br>

```python

params = {
    "session_token": token,
    "company": company_id,
    "from": start_date, #YYYYMMDDHHMMSS
    "to": end_date #YYYYMMDDHHMMSS
}

response = requests.get(API_URL + "invoices/", params=params)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/invoices/?session_token=0f7b3b4e-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&company=a2d451a3-1bc1-11e8-bb7e-002590a8d6d3&from=20231101000000&to=20231101235959
```

<b> To do this on the app </b>, first make sure that a company is selected,than select dates (1) and click on the "Get invoices" button (2).<br>
After that, the invoices list will appear in the designated area.<br><br>

![App Invoices for company](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/Get_Invoices.png)
</details>

<!-- Requesting station sensors -->
<details>
<summary> <h2> Requesting station sensors </h2></summary>

To get the station sensors, we need to send a GET request to the station sensors endpoint with the session id, station id and from date as parameters.<br>

```python

params = {
    "session_token": token,
    "station": station_id,
    "from": start_date #YYYYMMDDHHMMSS
}

response = requests.get(API_URL + "sensors/", params=params)
# The full request is: https://services.triple-sense.com:7455/tsense-rest/sensors/?session_token=0f7b3b4e-1a9c-4f3d-8bb9-419e4a828442872277D9237A7D5490E11F848DBC98C4AD9E6BA458C4D8C89FD27B2983C7D239&station=56a11367-c25a-11e7-a55e-002590a8d6d3&from=20231101000000
```

The response is a JSON object that contains the station sensors list.<br>
```json
[
  {
    "id": 1639819055,
    "created": "2023-11-06 23:59:41",
    "numberOfSensors": 1,
    "levelSensor1": 2115,
    "volume1": 12030.83,
    "product1": "סולר"
  }
]
```
<details>
  <summary><b>JSON details</b></summary>
  <br>

  - `id`: Unique sensor ID.

  - `created`: When was the record created (Unix timestamp).

  - `numberOfSensors`: Number of sensors.

  - `levelSensor#`: Level sensor value.

  - `volume#`: Volume value.

  - `product#`: Product name.

  > Note: The # represents the sensor number. 

</details>

<br>
<b>To do this on the app</b>, first make sure that a station is selected,than select dates (1) and click on the "Get station sensors" button (2).<br>
After that, the station sensors list will appear in the designated area .<br><br>

![App Station sensors](https://github.com/natavservices/tsense/blob/master/TSenseRestDemo/Images/Get_stationSensors.png)
</details>
  