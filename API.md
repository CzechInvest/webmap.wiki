## Functions

<dl>
<dt><a href="#setCenter">setCenter(x, y, projCode)</a></dt>
<dd><p>Set the center of the current map view.</p>
</dd>
<dt><a href="#getCenter">getCenter(projCode)</a> ⇒ <code>Array.&lt;number, number&gt;</code></dt>
<dd><p>Get the view center.</p>
</dd>
<dt><a href="#setZoom">setZoom(z)</a></dt>
<dd><p>Set zoom of the current map view.</p>
</dd>
<dt><a href="#getZoom">getZoom()</a> ⇒ <code>number</code></dt>
<dd><p>Set zoom of the current map view.</p>
</dd>
<dt><a href="#setBaselayerStyle">setBaselayerStyle(style)</a></dt>
<dd><p>Set style of baselayer.</p>
</dd>
<dt><a href="#setBaselayerVisibility">setBaselayerVisibility(visible)</a></dt>
<dd><p>Set visibility of baselayer.</p>
</dd>
<dt><a href="#setBaselayerOpacity">setBaselayerOpacity(opacity)</a></dt>
<dd><p>Set opacity of baselayer.</p>
</dd>
</dl>

<a name="setCenter"></a>

## setCenter(x, y, projCode)
Set the center of the current map view.

**Kind**: global function  
**Api**:   

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> |  | The x coorinate (longitude) of the view. |
| y | <code>number</code> |  | The y coorinate (latitude) of the view. |
| projCode | <code>string</code> | <code>&quot;EPSG:4326&quot;</code> | Optional. The projection code of coordinates. |

<a name="getCenter"></a>

## getCenter(projCode) ⇒ <code>Array.&lt;number, number&gt;</code>
Get the view center.

**Kind**: global function  
**Returns**: <code>Array.&lt;number, number&gt;</code> - The center of the view.  
**Api**:   

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| projCode | <code>string</code> | <code>&quot;EPSG:4326&quot;</code> | Optional. The output projection code. Default EPSG:4326. |

<a name="setZoom"></a>

## setZoom(z)
Set zoom of the current map view.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| z | <code>number</code> | The zoom level. |

<a name="getZoom"></a>

## getZoom() ⇒ <code>number</code>
Set zoom of the current map view.

**Kind**: global function  
**Returns**: <code>number</code> - The current zoom level.  
**Api**:   
<a name="setBaselayerStyle"></a>

## setBaselayerStyle(style)
Set style of baselayer.

**Kind**: global function  
**Api**:   

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| style | <code>string</code> | <code>&quot;dark-v9&quot;</code> | Possible values 'bright-v9', 'dark-v9', 'bright-v9', 'light-v9', 'streets-v9', 'satellite-v9' |

<a name="setBaselayerVisibility"></a>

## setBaselayerVisibility(visible)
Set visibility of baselayer.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| visible | <code>bool</code> | Visibility of base layer. |

<a name="setBaselayerOpacity"></a>

## setBaselayerOpacity(opacity)
Set opacity of baselayer.

**Kind**: global function  
**Api**:   

| Param | Type | Description |
| --- | --- | --- |
| opacity | <code>number</code> | Opacity of base layer (range: 0 - 1). |
