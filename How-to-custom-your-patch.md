# custom your own patch for your turret:
## add patch:
<code>
<?xml version="1.0" encoding="UTF-8"?>
<Patch>
  
  <Operation Class="PatchOperationFindMod">
	<mods>
		<li>Ground Turret Mod</li>
	</mods>
	<match Class="PatchOperationSequence">
		<success>Always</success>
		<operations>
			<li Class="PatchOperationAdd">
				<xpath>Defs/ThingDef[defName="yourturret1"]/comps</xpath>
			<value>
				<li Class="FP_GTM.CompProperties_FP_GTM_B">
				<CustomxPath>UI/Commands/GTMunburrow change here!</CustomxPath>    <!-- important! -->
				</li>
			</value>
			</li>
			<li Class="PatchOperationAdd">
				<xpath>Defs/ThingDef[defName="yourturret2"]/comps</xpath>
			<value>
				<li Class="FP_GTM.CompProperties_FP_GTM_B">
				<CustomxPath>UI/Commands/GTMunburrow change here!</CustomxPath>    <!-- important! -->
				</li>
			</value>
			</li>
			
		</operations>
	</match>
  </Operation>

</Patch>
</code>

