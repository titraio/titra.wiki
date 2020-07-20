The built-in Wekan integration of titra enables you to plan your project tasks in Wekan using the agile methodology and track time against these very tasks when you and your time work on them. This is powerful combination which can be used to efficiently execute projects of any size and duration.

## Prerequites
1. A titra environment (preferable secured over HTTPS) e.g. [app.titra.io](https://app.titra.io)
2. A Wekan environment (preferable secured over HTTPS). Attention, if the environments are served from different hosts, make sure the Access-Control-Allow-Origin header is set to allow access from the the titra environment.

For 2. this is in particular the CORS environment variables of Wekan, to enable CORS for all domains you can use the following settings: CORS=*, CORS_ALLOW_HEADERS=Authorization. More details can be found in the corresponding Wekan [documentation](https://github.com/wekan/wekan/blob/1617577378fc17ca09fd3ef34f24e02c2889aa9f/docker-compose.yml#L295-L301).

## How to enable and configure the Wekan integration in titra
1. Enable the Wekan integration in titra
[[/images/titra_enable_wekan_integration.png|alt=Enable Wekan integration]]
2. Edit the project you want to link to a Wekan board
[[/images/titra_edit_project.png|alt=Edit titra project]]
3. Click on "Export board" in the Wekan board menu
4. In the submenu Right click on "Export board to JSON" to copy the Wekan board URL
[[https://user-images.githubusercontent.com/11456790/87809202-485f3680-c85b-11ea-9f12-8396a08d8407.png|alt=Export Wekan board]]
4. Paste the copied URL to the project Wekan integration field, click on "Check" to validate the URL
[[https://user-images.githubusercontent.com/11456790/71977402-fe94f400-3218-11ea-9d9c-a84c12e28b68.png|alt=validate Wekan URL]]
5. If the provided URL is valid and can be reached from titra, the available lists will be retrieved from Wekan. Select the list you want to use as source for time-tracking and click on "Save".
[[https://user-images.githubusercontent.com/11456790/71977908-54b66700-321a-11ea-9809-6ed9d68a95bc.png|alt=Select Wekan list]]
6. Verify the Wekan integration works by searching for a card in the track time view
[[/images/titra_track_time.png|alt=Verify Wekan integration]]