# ibis overview

## ibis elements

### _view_ element
    <view></view>

### _data_ element
    <data></data>

### _attr_ and _attrset_ elements
    <attr></attr>
    <attrset></attrset>
    
    <attr for="foo" as="bar" name="class" value="pink" trigger|toggle|radio>...</attr>

### _save_ element
    <save></save>

### _prev_ element
    <prev></prev>

### _next_ element
    <next></next>

## ibis attributes

### _bind_ attribute
    bind="..."

### _view_ attribute
    view="..."

### _call_ attribute
    call="..."

### _test_ attribute
    test="..."

### _true_ attribute
    true="..."

### _false_ attribute
    false="..."

### _case_ attribute
    case="true|false"

### _key_ attribute
    key="{{...}}"

### _as_ attribute
    as="..."

### _for_ attribute
    for="foo"
    for="foo bar baz"

### _id_ attribute
    id="..."

### _ns_ attribute
    ns="..."

### _name_ attribute
    name="..."

### _value_ attribute
    value="..."

### _type_ attribute
    type="json|html|page|hist|radio|toggle|trigger"

### _src_ attribute
    src="..."

### _page_ attribute
    page="all|none|N"

### _wrap_ attribute
    wrap="inner|outer"

### _data-*_ attribute
    data-foo="..."

### _map_ attribute
    map="..."

## ibis methods

### _registerBindData_ method
    document.registerBindData(name, data)

### _registerViewHtml_ method
    document.registerViewHtml(name, html)

### _registerCallHandler_ method
    document.registerCallHandler(eventType, name, handler [, debounce])
Where `eventType` is one of any DOM events (click, etc), `name` is any valid key-string, `handler` is a custom function which accepts a DOM node on which the event took/is taking place, and `debounce` is an integer delay value between when the event will be fired (0 is no delay/debounce).

### _removeCallHandler_ method
    document.removeCallHandler(eventType, name)

### _registerDataParser_ method
    document.registerDataParser(name, parser)

### _registerHtmlParser_ method
    document.registerHtmlParser(name, parser)

    function parser(source, callback) {
      // do parse or error
      callback(error, html);
    }