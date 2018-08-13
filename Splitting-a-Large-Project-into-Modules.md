Even a beginner knows that splitting a large software project into modules has become the best practice of programming from the times immemorial. Object-oriented programming languages induce us to map a problem area on a class hierarchy. After we do this, we can treat each class as a module. 

XSLT does not give us an explicit criterion for splitting a project into modules. We have to invent it ourselves for each project. Since XSLT is basically about transforming structured data to structured or human-readable representation, the following idea seems me organic. A project should include four types of modules:

* Input-related modules
* Temporary database modules
* Business-logic modules
* Output-related modules

I mean here by a module a set of templates and functions stored together in a file. 

Use input-related modules for checking input data and for loading it to a temporary database. Associate an input-related module with each type of data your project should parse: a topic, a record, any information item, etc. Hide source data polymorphism into input-related modules. For example, an input-related module should care if elements `<animal>rabbit</animal>` and `<animal species="rabbit"/>` are both allowed in your input files. Other modules should not care about issues like this. 

A temporary database is an XML document that reflects things and relations existing in a subject area. It exists while an XSLT processor applies a stylesheet to an input document. You can keep a temporary database in memory or in a file. A temporary database should contain data that is wittingly consistent. A data block having no mandatory fields or having broken links on other data blocks should never appear in a temporary database. Make input-related modules responsible for the consistency of data in a temporary database.

Business-logic modules should provide templates and functions that move a temporary database from one state to another. Use business-logic modules for enriching a temporary database with data that should come out from your application. For example, a temporary database contains data about animals that live in a zoo. A business-logic module could append there (by rebuilding a temporary database) some statistics concerning the animals. Business-logic modules should not deal with data representation. 

Use output-related modules for producing a required outcome. Associate an output-related module with each type of data your application should write out: a TOC, a web page, a product card, a flowchart, etc. Templates and functions residing in output-related modules should process data that is ready for rendering. They should never perform any transformations or calculations related to a business-logic. 

Templates and functions that implement business-logic and produce output should never take direct access to a temporary database. Instead, they should refer to templates and functions that map queries based on business-logic on particular elements and attributes of a temporary database. Compare two code snippets given below.
Accessing a temporary database directly by XPath.

`<xsl:copy-of select="$dbZoo//animal[@numOfLegs=4 and @area='Australia']]"/>`

Using a template for retrieving data from a temporary database.

    <xsl:apply-templates select="$dbZoo" mode="zoo.db.select">
        <xsl:with-param name="numOfLegs" select="4"/>
        <xsl:with-param name="area" select="'Australia'"/>
    </apply-templates>

The first approach gives you higher flexibility at the moment. On the other hand, with this approach, you will have to check and probably rewrite each query in your project if a temporary database format changes. Imagine, you have got a new requirement: multiple areas should be allowed for animals. In order to implement this requirement, you decide to use area child elements instead of `@area` attribute in `animal` element. The update will affect each XPath expression dialing with areas. With the second approach, you will have to rewrite just a few templates. The second approach has a trad-eoff: you have to think over possible queries before implementing templates. 