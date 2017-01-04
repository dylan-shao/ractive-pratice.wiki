Welcome to the ractive-pratice wiki!
<!doctype html>
<html lang='en-GB'>

<head>
    <meta charset='utf-8'>
    <title>Ractive test</title>
    <link rel="stylesheet" type="text/css" href="style.css">
</head>

<body>
    <!--
       1. This is the element we'll render our Ractive to.
  -->
    <div id='container'></div>
    <!--
       2. You can load a template in many ways. For convenience, we'll include it in
       a script tag so that we don't need to mess around with AJAX or multiline strings.
       Note that we've set the type attribute to 'text/ractive' - though it can be
       just about anything except 'text/javascript'
  -->
    <script id='template' type='text/ractive'>
        <h1>Cost for {{count}}</h1>
        <label for="count">People</label>
        <input id="count" value="{{count}}" placeholder='how many people?'>
        <p></p>
        <label for="name">Name</label>
        <input i="name" value="{{newName}}" placeholder='please enter name'>
        <br>
        <label id="cost" for="cost">Cost </label>
        <input value="{{newCost}}" placeholder='please enter cost'>
        <button class="color-change" on-click="add:{{newName}},{{newCost}},{{count}}">Submit</button>
        <button class="color-change" on-click="save">Save</button>
        <button class="color-change" on-click='clearAll' style="background-color:#e05438">Clear All</button> {{txt}}
        <p></p>

        <table class='items'>
            <tr bgcolor='#4CAF50'>
                <th>#</th>
                <th>Name</th>
                <th>Cost ($)</th>
                <th>Total</th>
                <th>Avg</th>
            </tr>
            {{#each items: num}}
            <tr>
                <td>{{num+1}}</td>
                <td>{{name}}</td>
                <td>{{cost}}</td>
                <td>{{total}}</td>
                <td>{{avg}}</td>
            </tr>
            {{/each}}
        </table>
    </script>
    <!--
       3. You can always get the most recent stable version from the URL below.
       If you want the newest features (unstable!), use the 'edge' version instead:

           http://cdn.ractivejs.org/edge/ractive.min.js

       If you need IE8 support, change 'ractive' to 'ractive-legacy'.
  -->
    <script src='http://cdn.ractivejs.org/latest/ractive.min.js'></script>
    <!--
       4. We've got an element in the DOM, we've created a template, and we've
       loaded the library - now it's time to build our Hello World app.
  -->
    <script src="./script.js"></script>
</body>

</html>



var data = [],
    txt;
var ractive = new Ractive({
    el: '#container',
    template: '#template',
    data: {
        items: data,
        txt
    }
});
ractive.on('add', function(e, name, cost, count) {
    var total = (data.length >= 1 ? Number(data[data.length - 1].total) : 0) + Number(cost);
    var avg = total / count;
    data.push({ name: name, cost: cost, total: total.toFixed(2), avg: avg.toFixed(2) });
    ractive.set('items', data);
    ractive.set('txt', '');
});
ractive.on('clearAll', function() {
    if (data.length && confirm('Are you really want clear all the records?')) {
        data = [];
        ractive.set('items', data);
        ractive.set('txt', 'Deleted!');
    } else {
        ractive.set('txt', '');
    }
});




table {
    border-collapse: collapse;
    width: 100%;
}

th, td {
    text-align: left;
    padding: 8px;
}

tr:nth-child(even){background-color: #f2f2f2}

th {
    background-color: #4CAF50;
    color: white;
}

input {
    border: 2.5px solid #ccdef9; 
    -webkit-box-shadow: 
      inset 0 0 8px  rgba(0,0,0,0.1),
            0 0 16px rgba(0,0,0,0.1); 
    -moz-box-shadow: 
      inset 0 0 8px  rgba(0,0,0,0.1),
            0 0 16px rgba(0,0,0,0.1); 
    box-shadow: 
      inset 0 0 8px  rgba(0,0,0,0.1),
            0 0 16px rgba(0,0,0,0.1); 
    padding: 5px;
    background: rgba(255,255,255,0.5);
    margin: 0 0 10px 0;
}
.color-change {
  border-radius: 3px;
  font-size: 4px;
  padding: 5px 15px;
  cursor: pointer;
  color: #fff;
  background-color: #00A6FF;
  font-size: 1.0rem;
  font-family: 'Roboto';
  font-weight: 100;
  border: 1px solid #fff;
  box-shadow: 2px 2px 5px #AFE9FF;
  transition-duration: 0.5s;
  -webkit-transition-duration: 0.5s;
  -moz-transition-duration: 0.5s;
}

.color-change:hover {
  color: #006398;
  border: 1px solid #006398;
  box-shadow: 2px 2px 20px #AFE9FF;
}

  header {
    padding: 0;
    margin: 0;
  }

  .new-todo,
  .edit {
    margin: 0;
    width: 30%;
    font-size: 24px;
    font-family: inherit;
    outline: none;
    color: inherit;
    -webkit-box-sizing: border-box;
    box-sizing: border-box;
  }

  .new-todo {
    padding: 16px 16px 16px 60px;
    border: 1px dotted #ddd;
  }

  .edit {
    padding: 6px;
    border: 1px solid #999;
    box-shadow: inset 1px 1px 5px 0 rgba(0, 0, 0, 0.2);
  }

  label[for='toggle-all'] {
    display: none;
  }

  .toggle-all-container {
    position: absolute;
    top: 0;
    left: 0;
    width: 40px;
    height: 4em;
  }

  .toggle-all {
    position: absolute;
    top: -42px;
    left: -4px;
    width: 40px;
    text-align: center;
    border: none; /* Mobile Safari */
  }

  .todo-list {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .item {
    position: relative;
    font-size: 24px;
    border-bottom: 1px dotted #ccc;
    margin: 0;
  }

  .view {
    padding: 0 40px;
  }

  .item:last-child {
    border-bottom: none;
  }

  .item.editing {
    border-bottom: none;
    padding: 0;
  }

  .item.editing .edit {
    display: block;
    width: 100%;
    padding: 13px 17px 12px 61px;
    margin: 0;
  }

  .item.editing .view {
    display: none;
  }

  .toggle {
    text-align: center;
    width: 40px;
    /* auto, since non-WebKit browsers doesn't support input styling */
    height: auto;
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    margin: auto 0;
    outline: none;
    border: none; /* Mobile Safari */
    -webkit-appearance: none;
    /*-moz-appearance: none;*/
    -ms-appearance: none;
    -o-appearance: none;
    appearance: none;
  }

  .toggle:after {
    content: '\2713';
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%,-50%);
    font-size: 20px;
    color: #d9d9d9;
    text-shadow: 0 -1px 0 #bfbfbf;
  }

  .toggle:checked:after {
    color: #729d34;
    text-shadow: 0 1px 0 #669991;
  }

  .toggle-all::after {
    font-size: 28px;
  }

  .item label {
    word-break: break-word;
    padding: 15px;
    margin-left: 5px;
    display: block;
    line-height: 1.2;
    -webkit-transition: color 0.4s;
    -moz-transition: color 0.4s;
    -ms-transition: color 0.4s;
    -o-transition: color 0.4s;
    transition: color 0.4s;
  }

  .item.completed label {
    color: #a9a9a9;
    text-decoration: line-through;
  }

  .item .destroy {
    display: none;
    position: absolute;
    top: 0;
    right: 0;
    width: 40px;
    height: 100%;
    font-size: 22px;
    color: rgb(180,0,0);
    opacity: 0.3;
    cursor: pointer;
    -webkit-transition: all 0.2s;
    transition: all 0.2s;
  }

  .item .destroy:hover {
    opacity: 1;
  }

  .item .destroy:after {
    position: absolute;
    top: 55%;
    left: 50%;
    transform: translate(-50%,-50%);
    content: '\274C';
    line-height: 1;
  }

  .item:hover .destroy {
    display: block;
  }

  .item.editing:last-child {
    margin-bottom: -1px;
  }

  .footer {
    position: relative;
    height: 1.3em;
    color: #777;
    z-index: 1;
    text-align: center;
    background: #f9f9f9;
    padding: 0.5em;
    border-top: 1px dotted #adadad;
  }

  .todo-count {
    float: left;
    text-align: left;
  }

  .filters {
    margin: 0;
    padding: 0;
    list-style: none;
    position: absolute;
    right: 0;
    left: 0;
  }

  .filters li {
    display: inline;
    color: #83756f;
    margin: 2px;
    text-decoration: none;
    cursor: pointer;
  }

  li.selected {
    font-weight: bold;
  }

  .clear-completed {
    float: right;
    position: relative;
    line-height: 20px;
    text-decoration: none;
    background: rgba(0, 0, 0, 0.1);
    font-size: 11px;
    padding: 0 10px;
    border-radius: 3px;
    box-shadow: 0 -1px 0 0 rgba(0, 0, 0, 0.2);
  }

  .clear-completed:hover {
    background: rgba(0, 0, 0, 0.15);
    box-shadow: 0 -1px 0 0 rgba(0, 0, 0, 0.3);
  }
