* Possible to use for Information Services? http://10.0.0.75:3000/profile

  `refreshProfile() {
    return this.refresh('/profile.json', response => response.data);
  }

  async getProfile() {
    if (this.cachedObjects['/profile.json'] === undefined) {
      await this.refreshSystems();
    }`

brand
model
serial

Or just allow configurable?

* Filter Reminder Notifications. Does not seem to work: https://github.com/nebulous/infinitude/blob/master/defs/notification-reminder.xml