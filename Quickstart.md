This is an example setup on a fresh "Default Intermediate" installation.

*  Edit the `home` template and add a new RockGrid field called `rockgriddemo`

![image](https://i.imgur.com/Oww5LnF.png)

*  You'll find the new field on the `home` page edit screen:

![image](https://i.imgur.com/N02d52j.png)

* Add data to your RockGrid: Open the `Details` tab and see the usage instructions.

![image](https://i.imgur.com/sZ2AaaQ.png)

* Copy the example PHP code and you'll see data in your RockGrid:

![image](https://i.imgur.com/5p0ihyL.png)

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
![image](https://i.imgur.com/L9vsxhv.png)

You can also add the Grid to the frontend: Just add `$page->rockgriddemo` to `home.php`:

![image](https://i.imgur.com/kF9Efcj.png)

Note that RockGrid is definitely intended to be used in the backend. I tried to make it easy to use it in the frontend as well, but some plugins are still not tested on the frontend and may need dependencies only available in the backend by default (like jQuery, for example).

# Further instructions

*  Please see all the readme files in the module's repository. Most of the time you'll find a `readme.md` with general instructions and related `myplugin.md` files for plugins, coldefs etc. I did my best, but the docs are still far from perfect - any contribution via PRs is welcome ;)
*  See the [agGrid Docs](https://www.ag-grid.com/documentation-main/documentation.php) for the endless possibilities you get when using agGrid.
*  See the [forum post](https://processwire.com/talk/topic/19539-rockgrid-powerful-performant-and-beautiful-data-listing-tool/) for further help