# Get page basic details using JS from the NADA study detail page


```js
class NadaMetadataInfo {

  constructor() {    
  }

  getIDNO(){
    return $("#dataset-metadata-info").attr("data-idno");
  }

  getID()
  {
    return $("#dataset-metadata-info").attr("data-id");
  }

  getRepositoryID() {
    return $("#dataset-metadata-info").attr("data-repositoryid");
  }

  getCountry(){
    return $("#dataset-country").text();          
  }

  getYear()
  {
    return $("#dataset-year").text();
  }

  getTitle()
  {
    return document.title;
  }

  getMetadata(){
    return {
      'id':this.getID(),
      'idno':this.getIDNO(),
      'country':this.getCountry(),
      'title':this.getTitle(),
      'year':this.getYear(),
      'repositoryid':this.getRepositoryID()
    }
  }

}
```

# Usage

```js
   let info= new NadaMetadataInfo();

   #get Country name
   info.getCountry();

   #get Year
   info.getYear();

   #get all metadata
   info.getMetadata()


```