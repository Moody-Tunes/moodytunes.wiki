Filters for finding particular issues/Pull Requests

### Find All Releases

```
# From Pull requests
is:pr label:[Release] 
```

### Find All Issues Ready For Work
```
# From Issues
is:open is:issue -label:Draft -label:Blocked
```

### Find All Open Issues In Draft
```
# From Issues
is:open is:issue label:Draft
```
### Find All Open Blocked Issues
```
# From Issues
is:open is:issue label:Blocked
```