Imixs-office-Workflow uses the imixs lucene project for fulltext search.
See details about the Imixs Lucene Adapter project [here](https://github.com/imixs/imixs-adapters). 

## The Default settings

The Imixs Lucene Adapter project provides two EJBs 

 * LuceneSearchService - for fulltext search
 * LuceneUpdateService - to update/write the lucene index
 
The lucene Service EJBs are using the org.apache.lucene.analysis.standard.ClassicAnalyzer per default.
To escape search terms the LuceneSearchService prvides the method escapeSearchTerm(). All special characters, except the '*' will be escaped by a backslash.

The default operator for the Lucene Adaper Project is set to 'AND'. This is a different behavior as implemented by the Lucene QueryParser. To change the default operator back to 'OR' the imixs.property 'lucene.defaultOperator'

    lucene.defaultOperator=OR

### Configuration

The following parameters can be provided in the imixs.properties file:

 * lucence.indexDir - location of the lucen index files
 * lucence.fulltextFieldList - field list to be added into the 'content' of a indexed workitem
 * lucence.indexFieldListAnalyze - additional optional fields to be added into the document (can be used for field search)
 * lucence.indexFieldListNoAnalyze - additional optional fields to be added into the document (can be used for field search). Content will not be analyzed (tokenized).
 * lucence.matchingType - regexpression with workitem types to be indexed
 * lucence.matchingProcessID - regexpression with process ids to be indexed
 * lucene.defaultOperator - default operator (can be set to 'OR' / 'AND' - default = 'AND')
 

The default settings are:

	# Search Index Directory 
	lucence.indexDir=${imixs-office.IndexDir}
	
	# Fields to be added into the searchindex
	lucence.fulltextFieldList=txtsearchstring,txtSubject,txtname,txtEmail,txtUserName,namCreator,txtWorkflowAbstract,txtWorkflowSummary,_subject,_description,_name,_projectnumber,_projectname,_ordernumber,datDueDate,txtcommentlog,htmldescription,htmldocumentation
	lucence.indexFieldListAnalyze=
	lucence.indexFieldListNoAnalyze=type,$UniqueIDRef,$created,$modified,$ModelVersion,namCreator,$ProcessID,datDate,txtWorkflowGroup,_supplier
	# Matching Patterns to index a workitem
	lucence.matchingType=workitem|workitemarchive|profile
	lucence.matchingProcessID= 




## Keyword Search

The Imixs LuceneSearchService uses the Lucene KeywordAnalyzer to parse a given search term. This means that a search phrase is taken as is. For example:

    rs/82550/201618 

will search exactly for the keyword 'rs/82550/201618'.
Also the phrase 

    europe/berlin

will start a search for the keyword 'europe/berlin'. 
This sometimes leads to an unexpected search result, because the Imixs LuceneUpdateService is using the 'ClassicAnalyzer' per default to create the luncene index. And this analyzer will splitt 'europe/berlin' into ''europe' and 'berlin'.  If you need to seach for an exact keyoword you need to add the corresponding field into the imixs.property value 'lucence.indexFieldListNoAnalyze'. This will create a document field with the exact keyword independent form the content and it will not be split up by the ClassicAnalyzer. But in this case you need to specify the document field also in your query. See the following example:

    (_country:europe\/berlin)

This lucene search query will search for the keyword 'europe/berlin' in the document field '_country'.

**Note:** All other content of a workitem will typically be stored into the document field 'content' and analyzed by the ClassicAnalyer which will - as explained before - split up the keyword into two separate words. 

### Normalze a Search Term. 
The Imixs LuceneSearchService provides a static method 'normalizeSearchTerm'. This method can be used to split up a search term in separate phrases in the same way as the term would be split up by the Lucene ClassicAnalyzer. 
So for example the search term:

    europe/berlin

will be modified by this method into: 

    europe berlin

The normalizeSearchTerm method takes care about article numbers supported by the ClassicAnalyzer. 
So the following search term 

    europe/berlin rs/82550/201618

will result in

     europe berlin rs/82550/201618

and will return all workitems containing the keywords 'europe', 'berlin' and 'rs/82550/201618'
