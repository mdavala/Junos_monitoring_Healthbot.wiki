Welcome to the Junos_monitoring_Healthbot wiki!

Healthbot Notification happens in below two scenarios,
1. When the rule is first initialized and the status is not green
2. When there is a change of state

As per these two conditions, now we know that we don't receive the webhook notifications when the device remains in particular state all the time. Let's get started with configuring webhook notifications and how to debug it.

Firstly, we need webhook listener. So please check my repo for simple_flask_webhook.py under python_code. Run it in your server with below command.
## python3 simple_flask_webhook.py

Here, what we are doing is creating a listener for its incoming webhooks and prints the post requests. If it is valid post request, we print it and returns 200 Otherwise we abort the request with 400.

Once your listener is ready, lets go and build things needed on healthbot side. Healthbot needs a notification text block, so that it knows to whom it should reach when the above two notification conditions met. Please check my repo for webhook_notification.txt under helper_files directory. This is the simple webhook_notification json syntax accepted by healthbot. you may have to fill your server ip (where your listener is liestening)

Then you may push this notification with curl/GUI/python requests. I am pushing the notification to healthbot using python. Before we are pushing this notification to healthbot, we need healthbot api URL and respective headers, so that we can make use of wonderful python library requests to take care of this task.

hb_api_url = 'https://'+ healthbot-server-ip + ':8080/api/v1' 
headers = { 'Accept' : 'application/json', 'Content-Type' : 'application/json' }

Cool. Lets say your notification is,
>>> notification = notification = """{
...                  "notification-name": "test_webhook",
...                  "description": "simple webhook testing from healthbot",
...                  "http-post": {
...                       "url": "http://A.B.C.D:5000/"
...                   }
...             }"""

>>> import yaml

>>> n =yaml.load(notification)

>>> import json

>>> payload = json.dumps(n)

>>> r = requests.post(hb_api_url + '/notification/' + notification['notification-name'] + '/', auth=HTTPBasicAuth(authuser, authpwd), headers=headers, verify=False, data=payload)

>>> print (r)

We will see success response 200 stating that notification is pushed to healthbot. Now we have to commit the configurations.
>>> r = requests.post(hb_apiurl + '/configuration', auth=HTTPBasicAuth(authuser, authpwd), headers=headers, verify=False)

>>> print (r)

We will get 200 response for successful commit configs. Now we have notification in healthbot and webhook listener in our server. Attach this notification to device groups using GUI.
1. Go to healthbot dashboard
2. Click on device-groups name
3. You will see Edit <device-group name>. Scroll a bit to find the notification at the bottom. Check Send notifications to Alarm Manager?
4. click on major, minor and normal and set your notification(you will find notification-name field value in notification as your notification name in healthbot)
5. Save and deploy

Once that is done you have to receive your webhook messages on your listener side. Typical webhook message looks like,
{'rule': 'interface_statistics', 'device-id': 'LA-1afqw04', 'keys': {'_playbook-name': 'playbook-name', 'interface-name': 'ge-0/0/8', 'sensor': 'sensor_1000_1_3:/junos/system/linecard/interface/traffic/:/interfaces/:PFE', '_instance-id': '["if_Stats"]', 'device': '17.A.B.C'}, 'group': 'LA-Trasfagfan', 'topic': 'external', 'trigger': 'in-traffic', 'message': 'ge-0/0/8 input traffic is above high threshold(4.8e+07 octets)'}

# Debug webhook listener from healthbot manually

If you are not receiving webhook message on your listener side then you may need to check whether any firewall is in between healthbot and listener. Just to debug it more, go to python3 terminal in your healthbot.
and try to post this message as a post request to listener manually.
message = {'rule': 'interface_statistics', 'device-id': 'LA-1afqw04', 'keys': {'_playbook-name': 'playbook-name', 'interface-name': 'ge-0/0/8', 'sensor': 'sensor_1000_1_3:/junos/system/linecard/interface/traffic/:/interfaces/:PFE', '_instance-id': '["if_Stats"]', 'device': '17.A.B.C'}, 'group': 'LA-Trasfagfan', 'topic': 'external', 'trigger': 'in-traffic', 'message': 'ge-0/0/8 input traffic is above high threshold(4.8e+07 octets)'}

url = "http://A.B.C.D:5000/"

headers = {'Content-Type': 'application/json'}

>>> response = requests.post(url=url, json=message, headers=headers)

You have to see 200 response as response and you will see message printed on listener,

webhook
{'keys': {'device': '17.A.B.C', 'sensor': 'sensor_1000_1_3:/junos/system/linecard/interface/traffic/:/interfaces/:PFE', '_playbook-name': 'playbook-name', 'interface-name': 'ge-0/0/8', '_instance-id': '["if_Stats"]'}, 'trigger': 'in-traffic', 'message': 'ge-0/0/8 input traffic is above high threshold(4.8e+07 octets)', 'group': 'LA-Trasfagfan', 'topic': 'external', 'rule': 'interface_statistics', 'device-id': 'LA-1afqw04'}
172.A.B.C - - [06/Dec/2018 19:05:12] "POST / HTTP/1.1" 200 -

If you are getting 400 response here, then there should be fundamental issue with your setup itself. 

I hope it helps!!!