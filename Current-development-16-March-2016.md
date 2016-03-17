## Rearrange the XML data
### Define data structure
![Data Structure](https://docs.google.com/drawings/d/1VeTHNV7lOum0cUweJuDhB0acCozkUEgVadqvZPFCyj4/pub?w=960&amp;h=720)

`ccRecord`, `ccPatient` and `ccEpisode` are S4 class which hold the data from the XML file. The XML file will be first broken down into inidvidual episodes, which will be held by `ccEpisode`. Afterward, `ccEpisode` will be allocated to its corresponding patients (`ccPatients`). Likewise, at the end, we use `ccRecord` to wrap up all the `ccPatients`.

### Data acquiring


### manipulating data