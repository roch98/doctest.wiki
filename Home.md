# How to host your own iframe-task
If you want to use your own webserver to host a task-form, you can now integrate this form as an iframe in the clickworker workspace. Clickworkers can than work inside the iframe and submit the results.

The complete process works as follows:
1. Create a task template where you specify the target crowd (country, age, gender).
2. Create as many tasks as you would like to have users to work on your iframe.
3. After a clickworker submits your form send us a postback to let us know about the results.
4. Optional: If you want to review the results, you have seven days to accept/reject the results. If you do not want to review every results, then the clickworker gets paid immediately.

Now we will go over each step in more details, providing some example requests.

## Create a task template:

`POST https://sandbox.clickworker.com/api/marketplace/v2/customer/task_templates`

```xml
<task_template>
  <code>my_project</code>
  <name>Web-Recherche</name>
  <titles>
    <de>Make some google searches</de>
    <en>Make some google searches</en>
  </titles>
  <descriptions>
    <de>Hier sollte Ihr Briefing für die clickworker stehen.</de>
    <en>Here you should describe the instructions for the clickworkers.</en>
  </descriptions>
  <product>
    <link href="/api/marketplace/v2/products/ExternalForm" rel="product"
type="application/xml"/>
    <attributes>
      <code>external_form_country</code>
      <value>de</value>
    </attributes>
    <attributes>
      <code>external_form_payment</code>
      <value>100</value>
    </attributes>
    <attributes>
      <code>external_form_age_from</code>
      <value>20</value>
    </attributes>
    <attributes>
      <code>external_form_age_to</code>
      <value>60</value>
    </attributes>
    <attributes>
      <code>external_form_gender</code>
      <value>a</value>
    </attributes>
    <attributes>
<code>external_form_with_buyoff</code>
 
<value>yes</value>
    </attributes>
  </product>
  <form>
    <elements>
      <is_output>false</is_output>
      <titles>
        <de>iframe_url</de>
        <en>iframe_url</en>
      </titles>
      <is_mandatory>true</is_mandatory>
      <type>hidden</type>
      <item_code>iframe_url</item_code>
      <sort_order>10</sort_order>
    </elements>
  </form>
</task_template>
```

In the code-property you need to set a unique id for your template. In this case we set it to „my_project“.
You can configure different attributes to specify your target crowd:
1. external_form_country (mandatory) 
With this you can choose the country where our Clickworkers need to be located to participate in your project. Valid country-codes are: at (Austria), be (Belgium), gb (Great Britain), es (Spain), pt (Portugal), pl (Poland), nl (Netherlands), it (Italy), in (India), fr (France), de (Germany), ca (Canada), us (USA), ch (Suisse).
2. external_form_payment (mandatory) 
Here you enter the Clickworker’s fee to participate in your project. We will add 40% to the amount for your invoice. Please offer a reasonable fee to make sure enough of our Clickworker’s are motivated to participate. The number will be interpreted as Cent (1/100) from your configured customer currency.  
3. external_form_age_from (mandatory) 
Here you can enter the minimum age of the Clickworker’s to participate (18- 99).  
4. external_form_age_to (mandatory) 
Here you can enter the maximum age of the Clickworker’s to participate (18- 99).  
5. external_form_gender (optional) 
Here you can enter the wanted gender of the Clickworkers to participate. Valid values are f (female) and m (male) or a (all).
6. external_form_with_buyoff (mandatory) If you set buyoff to no then the results are accepted automatically and the Clickworker gets paid immediately. If you set it to yes then you have seven days to review the results and call our accept/reject endpoints.
7. external_form_timeout (optional)
If you set this to some value (in seconds) than all tasks should be completed within this time value after task creation - after that the tasks will be canceled.
8. Bulk Submit
By default there is one task per job. But it's possible to define number of tasks per single job with external_form_max_jobs



