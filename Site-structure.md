The HSM site is the main product for visualizing data coming to the server. It has the following structure:
* Tree;
* Products;
* Access keys;
* Users;
* Personal Area;
* Configuration;
* Personal Area;
* API.
Let's take a look at each of the blocks below.

## Tree
### Work with Tree
A tree structure is used to present information about products connected by customers to the HSM site. A tree structure is one way of representing a hierarchical structure in a graphical way. It is so called due to the fact that it visually looks like an upside down tree. Tree example below:

![image](https://user-images.githubusercontent.com/43994777/220882637-0e35aa2e-f97c-4905-bde9-95653407697f.png)

The tree structure displays all products, nodes and sensors. Each of the above has 4 possible statuses (the order of the statuses, displays their priority, from lowest to highest, from top to bottom):
* OffTime (
![image](https://user-images.githubusercontent.com/43994777/220883375-586c9f6c-f30a-4363-ac96-91216fffebb0.png)) - no data available due to schedule settings on the client or server application;
* Ok (
![image](https://user-images.githubusercontent.com/43994777/220883498-07d6695a-b863-4637-9fb8-44363e23706e.png)) - the data received by the sensor corresponds to the expected result;
* Warning (
![image](https://user-images.githubusercontent.com/43994777/220883638-c9cd4bd5-c059-46f8-a456-30b39dc1aa61.png)) - data received by the sensor, requires attention and verification, because errors are possible;
* Error (
![image](https://user-images.githubusercontent.com/43994777/220883712-79809a2e-8a02-41ed-8026-f0d1dd71e173.png)) - the data received by the sensor contains an error.

The user has the ability to set up alerts, ignore the sensor, edit product metadata by right-clicking on the product.

![image](https://user-images.githubusercontent.com/43994777/220883836-1b2cd135-14a1-4413-807f-bee07e30a3c8.png)

The list of parameters available to the user depends on the rights granted to him on the site. Rights and accesses will be described in more detail in the Roles section on the site.

### Products indication

In addition to displaying statuses on the tree, the user sees an indication of notifications for products. Types of indication on the tree:

* Connected personal notification in telegram (
![image](https://user-images.githubusercontent.com/43994777/220884342-a5284155-14d4-43e8-94df-cc30f2fe87fb.png));
* Group notification is connected in telegram(
![image](https://user-images.githubusercontent.com/43994777/220884436-2794386b-4074-4fc6-8ea3-c58907ae03fc.png));
* Telegram notifications are disabled(
![image](https://user-images.githubusercontent.com/43994777/220884554-ee4c24ba-94c5-4ac6-adbd-16489a0c922e.png)).
![image](https://user-images.githubusercontent.com/43994777/220884220-ff99145d-f1a2-4253-97bd-6eaae5bbfe87.png)

### Data filtering

For the convenience of working with the tree, filters are used that the user configures personally for himself. To call the filtering settings, click on the “Filters” button. The filter settings form appears as a pop-up window to the left of the tree:

![image](https://user-images.githubusercontent.com/43994777/220884807-52f3b977-ec3c-4386-8cd9-7a1fc713910b.png)

Possible filtering settings:
1. **Update tree interval** - time for updating statuses in the tree. Default = 5 seconds. Example: Update tree interval = 5 seconds. After updating the sensor status on the server, within 5 seconds the new status will be displayed on the tree.
1. **Status** - display sensors with the selected status on the tree. In this case, if the selected status is “lower” in priority than the one on the tree, then the status “higher” in priority will be indicated in the products and nodes. Example:
The tree is filtered to show all products, nodes and sensors with the status “Ok”, however there are sensors in the Bitmakerts Live product and node Feed Connections with the status “Error”. In this case, the user sees the nodes with the “Ok” status, and those products and nodes where there is an error is shown with the “Error” status, and the sensors that caused the error are not displayed directly. This is done so that in the case when the user monitors the system on the “Ok” status, there will be no error skipping situation.
1. **History** - this filter is used to add to the list the display of products for which there is no information. Either it did not come, or all data was cleared / deleted. FxClub Crypto Demo example below:
1. **Notification** - allows you to leave in the tree display sensors that have enabled (Telegram - ) or disabled (Ignored Sensors - ) personal notifications in the telegram.
1. **Blocked** - includes all products that have been blocked in the display. (This functionality is being removed at the moment).
1. **Sort By** - used to define the sort order:
   - By Name () - alphabetically, from A to Z. Used by default;
   - By Last Update () - by the time of the last update. That product will be higher, whose update time is closer to the current one. Example, at the given time 17:00, there are 3 products in the list of products: Product 1 (16:50), Product 2 (16:13), Product 3 (16:57). When using sorting by last update time, the order in which products will be displayed in the tree will be as follows (from top to bottom): Product 3, Product 1, Product 2.
1. **Apply** - This button is used to confirm and apply the filter option that the user has selected.




