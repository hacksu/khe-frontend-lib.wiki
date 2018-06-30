Given an ApiWrapper object wrapper, the sponsor info can be accessed using wrapper.sponsorSource.

### Get Sponsors
```
// getSponsors() => Promise<Sponsor[]>
```

Where a Sponsor is defined as:
```
export class Sponsor {
    _id: string;
    name: string;
    link: string;
    amount: number;
    imgUrl: string;
}
```

### Practical example

```
wrapper.getSponsors(function(data) {
  console.log("This code will run after it fetches all the sponsors!");
  console.log("We can see all the sponsors here: ", data);
}
