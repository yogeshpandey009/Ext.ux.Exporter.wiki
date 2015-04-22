Welcome to the Ext.ux.Exporter wiki!

There is a mistake in the readme.textile:
    var grid = new Ext.grid.GridPanel({
      store: someStore,
      tbar : [
        {
          xtype: 'exportbutton',//here should be xtype: 'exporterbutton'
          store: someStore
	  //Or you can use
          //component: someGrid
          //component: someTree
          //component: '#someGridItemId'
        }
      ],
      //your normal grid config goes here
    });
And I am sad that this Exporter cannot export multi-page grid.It only exports the current page content!