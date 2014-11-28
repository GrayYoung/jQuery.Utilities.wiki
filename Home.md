### [Demos](http://htmlpreview.github.io/?https://github.com/GrayYoung/jQuery.Utilities/blob/master/demos/index.html)

### <a name="jquerybrowser">jQuery.Browser</a>

**Description**: _Test the platform of the client._
Use jquery.browser as [http://api.jquery.com/jQuery.browser/](http://api.jquery.com/jQuery.browser/).
###### [Demos](http://htmlpreview.github.io/?https://github.com/GrayYoung/jQuery.Utilities/blob/master/demos/browser.html)
#### Extra you can test:
##### Devices
1. jQuery.mobile

##### Operation
1. jQuery.windows<br />
2. jQuery.mac<br />
3. jQuery.android<br />

---

### <a name="jqueryclearform">jQuery.ClearForm</a>

**Description**: _Clear the values of input elements except button elements, change the values into "" or remove checked or selected._
###### [Demos](http://htmlpreview.github.io/?https://github.com/GrayYoung/jQuery.Utilities/blob/master/demos/clear-form.html)
#### Options

##### defaultSelectedIndex
>**Type**: Integer | **Default**: -1
######
Default selected index of select elements when clearing inputs.
###### Code examples:
`$('form').clearForm({`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`defaultSelectedIndex : 0`<br />
`});`<br />
`//or`<br />
`$('select').clearForm({`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`defaultSelectedIndex : 0`<br />
`});`<br />

#### Events
##### cleared(event, ui)
>Triggered after all inputs in the form or the block was seleted were cleared.
* **event**<br />
Type: Event
* **ui**<br />
Type: Object<br />
<ul>
<li>**item**<br />
Type: jQuery<br />
The cleared block.</li>
</ul>

>_Note: The event object is empty but included for consistency with other events._
###### Code examples:
`$('form').clearForm({`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`cleared : function(event, ui) { }`<br />
`}});`

##### itemCleared(event, ui)
>Triggered after a input was cleared.
* **event**<br />
Type: Event
* **ui**<br />
Type: Object<br />
<ul>
<li>**item**<br />
Type: jQuery<br />
The cleared input.</li>
</ul>

>_Note: The event object is empty but included for consistency with other events._
###### Code examples:
`$('form').clearForm({`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`itemCleared : function(event, ui) { }`<br />
`}});`