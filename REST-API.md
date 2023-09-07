## REST API
The PrintWatch AI plugin provides a REST API for the DWC to interact with. 

### POST /machine/printwatch/set_settings
**Description:** 

Update a setting on the backend

**Inputs:**

_Request Body:_ 

> Type: application/json
```
{
  [Optional] api_key : string,
  [Optional] printer_id : string,
  [Optional] duet_ip : string,
  [Optional] camera_ip : string,
  [Optional] email_addr : string,
  [Optional] test_mode : bool,
  [Optional] monitoring_on: bool,
  [Optional] notication_threshold : float,
  [Optional] action_threshold : float,
  [Optional] buffer_length : int,
  [Optional] buffer_percent : int,
  [Optional] notify_action : bool,
  [Optional] pause_action : bool,
}
```

**Output:**
> Type: application/json
```
{
  status : int
}
```

Possible values of status are:

`8000`: Request successful.

`8001`: Request Error