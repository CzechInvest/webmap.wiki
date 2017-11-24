Store: 
```javascript 
filters: [{
    id: 1,
    attribute: 'sector',
    value: 'Czech invest'
  }, ...],
  datasets: [{
    id: 'dodavatele',
    src: '...'
  }, ...],
  layers: [{
    id: 'vrstvaJedna',
    datasetId: 'dodavatele',
    filterIds: 1,
    catId: 'doprava',
    visible: true,
  }, ...]
```