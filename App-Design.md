```javascript 
<div.cimap-app> 
  <Map> 
    <View> 
      <TileLayer /> 
      <Categories> 
        <Category> 
          <VectorLayer /> 
          <VectorLayer /> 
          <VectorLayer /> 
          ... 
        </Category> 
        <Category /> 
        <Category /> 
      </Categories> 
    </View> 
    <Compare> 
      <RightColumn /> 
      <LeftColumn /> 
    </Compare> 
  </Map> 
</div> 
``` 

```<Category />``` Komponenta vykreslujici ikonku, po rozkliknuti popover s vrstvami

```<VectorLayer />``` Komponenta bude vykreslovat jednotlive checkboxy a zaroven logiku kolem ol (ol.layer.Vector, ol.source.Vector)
