# Page Load Events
## Basic Page Load
```
{
  action: 'pageLoad',
  data: null, //for now
  page: 'basic_search'
}
```
## Advanced Page Load
```
{
  action: 'pageLoad',
  data: null, //for now
  page: 'advanced_search'
}
```
## Results Page Load
```
{
  action: 'pageLoad',
  data: {
    formType: 'basic|advanced',
    formData: {
      // The transformed form data from utilities/formToTrackingData.js
    },
    numResults: 10
  }
  page: 'results'
}
```
## Description Page Load
```
{
  action: 'pageLoad',
  data: {
    nctId: 'NCTxxxxxxx',
  },
  page: 'trial_description'
}
```
## Error Page Load
```
{
  action: 'pageLoad',
  data: TBD, //for now
  page: 'error_page'
}
```


# Click Events 
## Search Page

### Search Form

#### form submission complete
```
{
  action: 'click',
  data: {
    formType: 'basic|advanced',
    status: 'complete'
  },
  source: 'find_trials_button'
}
```
#### error on form submission 
```
{
  action: 'click',
  data: {
    formType: 'basic|advanced',
    status: 'error',
    message: 'attempted form submit with errors'
  },
  source: 'find_trials_button'
}
```
#### input validation error 
```
{
  action: 'blur',
  data: {
    formType: 'basic|advanced',
    field: 'age',
    status: 'input_error',
    message: 'Please enter a number between 1 and 120.'
  },
}
```
### Clear Form Link ( Advanced Search )
```
{
  action: 'click',
  data: {
    formType: 'advanced'
  },
  source: 'clear_form_link'
}
```
### Search Form Start ( On first user interaction with form )
```
{
  action: 'change',
  data: {
    formType: 'basic|advanced',
    status: 'start'
  },
  source: 'age_input'
}
```
### Search Form Abandon 
```
{
  action: 'leave',
  data: {
    formType: 'basic|advanced',
    status: 'abandon',
    field: 'age'
  },
}
```
### Search Form Abandon
```
{
  action: 'leave',
  data: {
    formType: 'basic|advanced',
    status: 'abandon',
    field: 'age'
  },
}
```

## Results Page

### Clicking a Results Page Link
```
{
  action: 'click',
  source: 'results_page_link',
  page: '/about-cancer/treatment/clinical-trials/search/r',
  data: {
    pageNum: 1,
    resultsPosition: 5 //This should be 1 based and not 0 based.
    formType: 'basic|advanced',
  }
}
```


### Clicking on _Start Over_ link
```
{
  action: 'click',
  data: {
    formType: 'basic|advanced',
  },
  source: 'start_over_link'
}
```

### Clicking on _Try a new search_ link
```
{
  action: 'click',
  data: {
    formType: 'basic|advanced',
  },
  source: 'try_a_new_search_link'
}
```

### Clicking on _Modify Search Criteria_ link
```
{
  action: 'click',
  data: {
    formType: 'basic|advanced',
  },
  source: 'modify_search_criteria_link'
}
```

***


### Print Results
#### Click on Print Results - with selections
```
{
  action: 'click',
  source: 'print_selected_button',
  data: {
    formType: 'basic|advanced',
    buttonPos: 'top|bottom',
    selectAll: true,
    selectedCount: 10,
    pagesWithSelected: [2,3]
  }
}
```

#### Click on Print Results - No selections
```
{
  action: 'click',
  source: 'print_selected_none_selected_button',
  data: {
    formType: 'basic|advanced',
  }
}
```

#### Max Selection Limit Reached
```
{
  action: 'click'
  source: 'print_selected_max_reached_button',
  data: {
    formType: 'basic|advanced',
  }
}
```


