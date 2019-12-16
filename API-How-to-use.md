# API - How to use

## How to use the API

There are two ways of using the API :

- **GET** : fetches data from the server and then updates some content on the client application.
- **POST/PUT/DELETE** : sends a form to the server - in order to create/update/delete some resources - and then displays a result message.

### How to use GET

Create an element with the `fetch-update` class and the following attributes :

- **href** : the URL to fetch data from
- **data-target** : the DOM element to upate
- **data-parser** : the name of the JSON parsing function
- **data-replace** : wether to override the DOM element target content or to append the data to it (possible values are "true" or "false")

#### Example

The target element and the trigger element :

```
<div id="fetch-target">
    The request result will be displayed here...
</div>

<button class="btn fetch-update" href="api/user" data-target="#fetch-target" data-parser="fetchParser" data-replace="true">Fetch !</button>
```

The JSON parsing function :

```
function fetchParser(data)
{
    return data['name'];
}
```

### How to use POST/PUT/DELETE

Create a form with the `fetch-submit` class and the following attributes :

- **action** : the URL to submit the form to
- **method** : the REST method
- **data-callback** *(optional)* : the name of the callback function
- **data-clear** *(optional)* : wether to clear the form inputs (possible values are "true" or "false")

#### Example

The form :

```
<form class="fetch-submit" action="api/changeName" method="POST" data-callback="callback_updateUsername">
            <div class="row">
                <div class="input-field col s12">
                    <i class="material-icons prefix">account_box</i>
                    <input id="name" name="name" value="{{ Auth::user()->name }}" type="text" class="validate">
                    <label for="name">Name</label>
                </div>
                <button class="btn pink waves-effect" type="submit">CHANGE NAME
                    <i class="material-icons right">send</i>
                </button>
            </div>
        </form>
```

The callback function :

```
function callback_updateUsername(json)
{
    // Updates the header username only on SUCCESS status
    if (json['status'] === 'SUCCESS')
    {
        let headerUsername = document.querySelector('#user-username');
        let usernameInput = document.querySelector('#name');

        headerUsername.innerHTML = usernameInput.value;
    }
}
```