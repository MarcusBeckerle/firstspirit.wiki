The problem: depending on the language selected in a form I want to show a dropdown list with different entries.
The real problem: the entries differ in number and content and have nothing in common, so just using the content in the currently selected language is not a valid solution. The entries have a field **element_lang** which describes if the entry belongs to a certain language.

So I needed a query like "give me all entries having the in my form selected locale as assigned language". With a rule I set a parameter for a query to achieve that:

### Query
    <QUERY entityType="myEntity">
        <FILTERPARAM parameter="lang" datatype="java.lang.String" value="DE"/>
        <AND>
            <EQ attribute="type" datatype="java.lang.String" value="regular"/> (this is not required but I use it for a static check)
            <EQ attribute="language_abbreviation" parameter="lang"/>
        </AND>
</QUERY>

### Form
    <CMS_INPUT_COMBOBOX
    name="st_my_element_with_query"
    allowEmpty="yes"
    hFill="yes"
    singleLine="no"
    sortOrder="ascending"
    useLanguages="yes">
        <CMS_INCLUDE_OPTIONS type="database">
            <LABELS>
                <LABEL lang="*">#item.name</LABEL>
            </LABELS>
            <QUERY name="maileon.my_db_name">
                <PARAM name="lang">element_lang</PARAM>
            </QUERY>
            <TABLE>my.table</TABLE>
        </CMS_INCLUDE_OPTIONS>
        <LANGINFOS>
            <LANGINFO lang="*" label="Selection" description="Please select...."/>
        </LANGINFOS>
    </CMS_INPUT_COMBOBOX>

### Rule
    <RULES>
        <ON_EVENT>
            <WITH>
                <PROPERTY name="LANG" source="#global"/>
            </WITH>
            <DO>
                <PROPERTY name="query.lang" source="st_my_element_with_query"/>
            </DO>
        </ON_EVENT>
    </RULES>

So as a result, when I select english in my form, I get a dropdown with all entries marked with **EN** in the **element_lang** in its database entry. If I select the german form, I get all elements marked with **DE**.