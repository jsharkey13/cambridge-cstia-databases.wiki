# Structuring an XML document

One way using just attributes of XML elements:
```xml
<xml>
    <database name="moviesdb">
        <table name="movies">
            <record id="tt0110357" title="The Lion King" year="1994" type="movie" minutes="88" />
            <record id="tt6105098" title="The Lion King" year="2019" type="movie" minutes="118" />
        </table>
    </database>
</xml>
```


Or another way using only values:
```xml
<xml>
    <database>
        <name>moviesdb</name>
        <table>
            <name>movies</name>
            <record> 
                <attribute>
                    <key>id</key>
                    <value>tt0110357</value>
                    <type>str</type>
                </attribute>
                <attribute>
                    <key>title</key>
                    <value>The Lion King</value>
                    <type>str</type>
                </attribute>
                <attribute>
                    <key>year</key>
                    <value>1994</value>
                    <type>int</type>
                </attribute>
                <attribute>
                    <key>type</key>
                    <value>movie</value>
                    <type>str</type>
                </attribute>
                <attribute>
                    <key>minutes</key>
                    <value>88</value>
                    <type>int</type>
                </attribute>
            </record>
            <record>
                <attribute>
                    <key>id</key>
                    <value>tt6105098</value>
                    <type>str</type>
                </attribute>
                <attribute>
                    <key>title</key>
                    <value>The Lion King</value>
                    <type>str</type>
                </attribute>
                <attribute>
                    <key>year</key>
                    <value>2019</value>
                    <type>int</type>
                </attribute>
                <attribute>
                    <key>type</key>
                    <value>movie</value>
                    <type>str</type>
                </attribute>
                <attribute>
                    <key>minutes</key>
                    <value>118</value>
                    <type>int</type>
                </attribute>
            </record>
        </table>
    </database>
</xml>
```


Or mixing the two together:
```xml
<xml>
    <database name="moviesdb">
        <table name="movies">
            <record id="tt0110357">
                <attribute name="title" type="str">The Lion King</attribute>
                <attribute name="year" type="int">1994</attribute>
                <attribute name="type" type="str">movie</attribute>
                <attribute name="minutes" type="int">88</attribute>
            </record>
            <record id="tt6105098">
                <attribute name="title" type="str">The Lion King</attribute>
                <attribute name="year" type="int">2019</attribute>
                <attribute name="type" type="str">movie</attribute>
                <attribute name="minutes" type="int">118</attribute>
            </record>
        </table>
    </database>
</xml>
```

Or using elements themselves for all the properties:
```xml
<xml>
    <database name="moviesdb">
        <movies>
            <movie>
                <id key="true">tt0110357</id>
                <title>The Lion King</title>
                <year>1994</year>
                <type>movie</type>
                <minutes>88</minutes>
            </movie>
            <movie>
                <id key="true">tt6105098</id>
                <title>The Lion King</title>
                <year>2019</year>
                <type>movie</type>
                <minutes>118</minutes>
            </movie>
        </movies>
    </database>
</xml>
```

These forms are all normalised, still. 
What would happen if we included actor, director, writer, producer, composer, etc, data inside them? 