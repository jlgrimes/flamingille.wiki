We use Redux because passing stuff like `userData` as a waterfall down 10s of components is a pain I don't want to have to deal with ever.

All redux files are stored in `src/redux/`.

The redux store looks like the following:

* **User Data** - We store the userData object passed in from Amazon auth. This is used for navigation conditional rendering, because we don't want to render screens based off the auth object itself (unless... nah seems like a bad idea... _unless_...). Helper actions include `setUserData` and `wipeUserData`.

### Why we don't have navigation in the store

As noted in [React Navigation docs](https://reactnavigation.org/docs/redux-integration/), it's not supported because it's too easy to shoot yourself in the foot and slow down / break your app. Fair enough.