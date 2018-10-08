This is an example setup on a fresh "Default Intermediate" installation.

*  Edit the `home` template and add a new RockGrid field called `rockgriddemo`

![image](/uploads/2a30a2df578a6032f886f5e0b217e423/image.png)

*  You'll find the new field on the `home` page edit screen:

![image](/uploads/78f6993b6e77315ea5ea0c4a3e244582/image.png)

* Add data to your RockGrid: Open the `Details` tab and see the usage instructions.

![image](/uploads/3b5a2f969cc749e7f2fc09f8ab59c5b2/image.png)

* Copy the example PHP code and you'll see data in your RockGrid:

![image](/uploads/c5956f729dad9415fa591da6b7285fcd/image.png)

* Modify the Grid to your needs via JavaScript:

```js
document.addEventListener('RockGridItemBeforeInit', function(e) {
  if(e.target.id != 'RockGridItem_rockgriddemo') return;
  var grid = RockGrid.getGrid(e.target.id);

  // set fixed column width
  var col = grid.getColDef('id');
  col.headerName = 'ID';
  col.width = 70;
  col.suppressSizeToFit = true;
  col.suppressFilter = true;

  var col = grid.getColDef('title');
  col.headerName = 'Page Title';
  
  var col = grid.getColDef('created');
  col.headerName = 'Page Created Time';

  // add coldef plugins (shortcuts for dates, numbers, etc)
  grid.addColDefPlugins({
    created: {name: 'date', format: 'DD.MM.YYYY HH:mm:ss'},
  });
});
```
![image](/uploads/203846a640cc114bed6eb9e19e0f2488/image.png)

You can also add the Grid to the frontend: Just add `$page->rockgriddemo` to `home.php`:

![image](/uploads/4ea45c9d0b46cca6b328783dfd817401/image.png)

Note that RockGrid is definitely intended to be used in the backend. I tried to make it easy to use it in the frontend as well, but some plugins are still not tested on the frontend and may need dependencies only available in the backend by default (like jQuery, for example).

# Further instructions

*  Please see all the readme files in the module's repository. Most of the time you'll find a `readme.md` with general instructions and related `myplugin.md` files for plugins, coldefs etc. I did my best, but the docs are still far from perfect - any contribution via PRs is welcome ;)
*  See the [agGrid Docs](https://www.ag-grid.com/documentation-main/documentation.php) for the endless possibilities you get when using agGrid.
*  See the [forum post](https://processwire.com/talk/topic/19539-rockgrid-powerful-performant-and-beautiful-data-listing-tool/) for further help