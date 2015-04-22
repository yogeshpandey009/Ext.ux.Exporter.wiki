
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

I am willing to find out a way to export the whole pages content.
Or you can contact me on happyyangyuan@163.com