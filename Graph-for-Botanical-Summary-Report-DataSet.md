![Arrow Tool](http://www.apcjones.com/favicon.ico) [Use Arrow Tool](http://www.apcjones.com/arrows)

# GRANDstack Botanical Summary Report

## Copy the code below to Arrow Tool
```
<ul class="graph-diagram-markup" data-internal-scale="1" data-external-scale="1">
  <li class="node" data-node-id="0" data-x="-199.18676280975342" data-y="-91.31959295272827">
    <span class="caption">PlantFamily</span><dl class="properties"><dt>botanicParentCode</dt><dd>String!</dd><dt>familyName</dt><dd>String! Unique</dd></dl></li>
  <li class="node" data-node-id="1" data-x="-718.3270263671875" data-y="-114.5305962562561">
    <span class="caption">Plant</span><dl class="properties"><dt>MTXCode</dt><dd>String! Unique</dd><dt>PlantName</dt><dd>String!</dd><dt>scientificNames</dt><dd>String!</dd><dt>NameBotanical</dt><dd>String!</dd></dl></li>
  <li class="node" data-node-id="4" data-x="-968.5659255981445" data-y="585.9747295379639">
    <span class="caption">Substance</span><dl class="properties"><dt>SubstanceName</dt><dd>String! Unique</dd><dt>Paramtext</dt><dd>String</dd><dt>ParamName</dt><dd>String</dd></dl></li>
  <li class="node" data-node-id="6" data-x="-1466.7561922073364" data-y="1278.809476852417">
    <span class="caption">Citation</span><dl class="properties"><dt>Citation</dt><dd>String! Unique</dd><dt>Author</dt><dd>String!</dd><dt>PublicationYear</dt><dd>Datetime!</dd><dt>Doctype</dt><dd>String!</dd></dl></li>
  <li class="node" data-node-id="10" data-x="-1733.0606155395508" data-y="240.69520378112793">
    <span class="caption">Analysis</span><dl class="properties"><dt>LabSampleCode</dt><dd>String! Unique</dd><dt>AnalyticalMethod</dt><dd>String</dd><dt>Expression_Result</dt><dd>String</dd><dt>Resval</dt><dd>Float</dd><dt>Unit</dt><dd>String</dd><dt>ResultType</dt><dd>String</dd></dl></li>
  <li class="node" data-node-id="11" data-x="59.71552085876465" data-y="650.3342990875244">
    <span class="caption">Experiment</span><dl class="properties"><dt>Plant</dt><dd>Plant!</dd><dt>PlantPart</dt><dd>PlantPart!</dd><dt>Preparation</dt><dd>String</dd><dt>StudyCategory</dt><dd>String</dd><dt>TestSubstance</dt><dd>Substance!</dd><dt>TestType</dt><dd>String</dd><dt>TestSpecies</dt><dd>String!</dd><dt>Strain</dt><dd>String</dd><dt>Sex</dt><dd>String</dd><dt>Route</dt><dd>String</dd><dt>ExpDuration</dt><dd>Int</dd><dt>ExpDurationDays</dt><dd>Int</dd><dt>DurationUnit</dt><dd>String</dd><dt>EndPoint</dt><dd>String</dd><dt>NumberIndividuals</dt><dd>Int</dd><dt>Qualifier</dt><dd>String</dd><dt>Value</dt><dd>Float</dd><dt>DoseUnit</dt><dd>DoseUnit</dd><dt>DoseUnitFullText</dt><dd>String!</dd><dt>ObservedEffect</dt><dd>String</dd><dt>Toxicity</dt><dd>String</dd><dt>TargetTissue</dt><dd>String</dd><dt>EffectDesc</dt><dd>String!</dd><dt>ToxicitySummary</dt><dd>String</dd></dl></li>
  <li class="relationship" data-from="0" data-to="1">
    <span class="type">has_member</span>
  </li>
  <li class="relationship" data-from="6" data-to="11">
    <span class="type">record</span><dl class="properties"><dt>title</dt><dd>String!</dd></dl></li>
  <li class="relationship" data-from="6" data-to="10">
    <span class="type">record</span><dl class="properties"><dt>title</dt><dd>String</dd></dl></li>
  <li class="relationship" data-from="10" data-to="4">
    <span class="type">found</span>
  </li>
  <li class="relationship" data-from="11" data-to="4">
    <span class="type">effect_desc</span><dl class="properties"><dt>effect_desc</dt><dd>String</dd></dl></li>
  <li class="relationship" data-from="1" data-to="10">
    <span class="type">criteria</span><dl class="properties"><dt>PartName</dt><dd>String!</dd><dt>Preparation</dt><dd>String</dd><dt>Prodtreat</dt><dd>String</dd></dl></li>
  <li class="relationship" data-from="1" data-to="11">
    <span class="type">criteria</span><dl class="properties"><dt>PartName</dt><dd>String!</dd><dt>Preparation</dt><dd>String</dd><dt>Prodtreat</dt><dd>String</dd></dl></li>
</ul>
```
![graph preview](https://github.com/yaonn/botanical_summary_report/blob/main/arrows.svg)