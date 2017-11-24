Adding new API endpoint means that some action is expected to be executed when the API is called. The action for the API can be done with following steps:

- Create API controller. `BaseCtrl` is located in `src/apps/base_ctrl.js`

```javascript
class APIAction1 extends BaseCtrl {
}
```

- Add some info regarding the API. This API can then be called from `<api-prefix>/actions/action1` using HTTP POST.

```javascript
class APIAction1 extends BaseCtrl {
    ...
    static get CLASSINFO() {
        return {
            INFO: 'Cool action',
            NAME: 'action1',
            URLPREFIX: 'actions',
            AUTHENTICATE: true,
            METHOD: 'post'
        };
    }
}
```

- Create the actual action. It should return promise.

```javascript
class APIAction1 extends BaseCtrl {
    ...
    action() {
        ...
        return Promise.resolve();
    }
}
```

- Export the controller

```javascript
module.exports = [
    {
        cls: APIAction1
    }
];
```

- Import the module in `src/router/api.js` and add to the list of available API routes

```javascript
const myActionAPIs = require(<name-of-module-where-action1-is-located>);
const apiRoutes = [].concat(myActionAPIs);
```

- Done, action is now available through the API

- More examples are available in https://github.com/jojanper/draal-jsapp/blob/master/src/apps/user/ctrl/v1/ctrl.js