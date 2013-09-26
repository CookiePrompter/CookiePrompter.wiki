```javascript
CookiePrompter.init({
        trackers: [{
            name: SiteImproveTracker,
            config: {
                scriptLocation: '/scripts/FakeSiteImprove.js',
                ready: function (cfg) {
                    equal(cfg.scriptLocation, '/scripts/FakeSiteImprove.js');
                    ok(true, 'tracker initialized');
                    start();
                }
            }
        }]
    });
```