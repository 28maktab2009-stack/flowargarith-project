
<?xml version="1.0"?>
<flowgorithm fileversion="4.2">
    <attributes>
        <attribute name="name" value="sardor"/>
        <attribute name="authors" value="user"/>
        <attribute name="about" value=""/>
        <attribute name="saved" value="2026-12-01 07:31:50 PM"/>
        <attribute name="created" value="dXNlcjtXSU4tQzY3NjdHRjlCSVE7MjAyNi0xMi0wMTswNzoxMDo0MiBQTTsyNzA1"/>
        <attribute name="edited" value="dXNlcjtXSU4tQzY3NjdHRjlCSVE7MjAyNi0xMi0wMTswNzozMTo1MCBQTTsxOzI4MTU="/>
    </attributes>
    <function name="Main" type="None" variable="">
        <parameters/>
        <body>
            <declare name="tezlik" type="Real" array="False" size=""/>
            <output expression="&quot;internet tezligini kiting&quot;" newline="True"/>
            <input variable="tezlik"/>
            <if expression="tezlik &gt;=100">
                <then>
                    <output expression="&quot;juda zor&quot;" newline="True"/>
                </then>
                <else>
                    <if expression="tezlik &gt;=50">
                        <then>
                            <output expression="&quot;yaxshi&quot;" newline="True"/>
                        </then>
                        <else>
                            <if expression="tezlik &gt;=20">
                                <then>
                                    <output expression="&quot;ortacha&quot;" newline="True"/>
                                </then>
                                <else>
                                    <if expression="tezlik &lt;=20">
                                        <then>
                                            <output expression="&quot;musrga at routerni&quot;" newline="True"/>
                                        </then>
                                        <else/>
                                    </if>
                                </else>
                            </if>
                        </else>
                    </if>
                </else>
            </if>
        </body>
    </function>
</flowgorithm>
