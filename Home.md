Welcome to the Leave-Management-System wiki!
 Following is the description of Web-Service APIs and JSON params needed.

1. applyLeave - this API is used to submit a leave request. It expects a authenticated user and expects the following JSON data as part of the request: 

    "leave" : {
    "fromDate" : "16/08/2016",
    "toDate" : "19/08/2016",
    "isHalfDay" : true,
    "type" : "1",
    "empid" : ""
    
  }

It returns errors if any of the input params is invalid. If "isHalfDay" is true the API considers only fromDate for the leave request.