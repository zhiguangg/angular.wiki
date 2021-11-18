gridOptionsSearch: GridOptions = {
  onGridReady: params => {
    this.gridOptionsSearch.api.sizeColumnsToFit();
  },
  animateRows: true,
  singleClickEdit: true,
  defaultColDef: {
    filter: true,
    sortable: true,
    resizable: true
  },
  excelStyles: [
    {
      id: 'yellowBackground',
      interior: {
        color: '#FFFF00',
        pattern: 'Solid'
      }
    }],
  columnDefs: [
    {
      colId: 'name',
      field: 'firstName',
      headerName: 'Name',
      cellRenderer: 'quickFilterHighlight'
    },
    {
      colId: 'name',
      field: 'firstName',
      headerName: 'Name',
      cellRenderer: 'quickFilterHighlight'
    },
    {
      colId: 'gender',
      field: 'gender',
      headerName: 'Gender',
      enableRowGroup: true,
      menuTabs: ['filterMenuTab', 'generalMenuTab'],
      cellRenderer: 'quickFilterHighlight'
    },
    {
      colId: 'date',
      field: 'date',
      headerName: 'Date of Birth',
      filter: 'date',
      valueGetter: (params) => {
        if (params.data) {
          const date = new Date(params.data.date);
          return new Date(date.getFullYear(), date.getMonth(), date.getDate());
        }
      },
      valueFormatter: (params) => {
        if (params.value) {
          return this._datePipe.transform(params.value, 'dd-MMM-yyyy');
        }
      }
    },
    {
      colId: 'worth',
      field: 'worth',
      headerName: 'Net Worth',
      type: 'numericColumn',
      filter: 'number',
      valueFormatter: (params) => {
        if (params.value) {
          return this._currencyPipe.transform(params.value, 'USD');
        }
      }
    }
  ],
  rowData: SAMPLE_DATA
};

<p>To highlight the quick search text in the visible columns, set the column cellRenderer to
     quickFilterHighlight. Having it set on all columns affects performance, so you can assign it only to
     columns which you expect to yield results in the search.</p>
 <div style="height: 250px;">
     <connect-grid [gridOptions]="gridOptionsSearch"></connect-grid>
 </div>