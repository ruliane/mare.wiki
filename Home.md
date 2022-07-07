# Project Description
FIM/MIM R2 MA Rules Extension Framework (hereafter FIM.MARE) is a framework for use with Management Agents in Forefront Identity Manager 2010 R2 (FIM2010 R2) or Microsoft Identity Manager 2016 (MIM2016). 

It enables FIM administrators to, declaratively, create advanced flow rules with a vast number of transform functions and even conditions for FIM2010 R2. This framework can be used as a replacement for Synchronization Rules (SR's) or as a supplement to these by using the FIM Synchronization Service to setup the advanced rules.

FIM.MARE reads declared flow rules from an XML configuration file which contains information about the management agent rules available.


# Differences with the original project (sorengranfeldt/mare)
This fork implements the following improvements:
- Ability to get attributes from multiple connectors
- Support for multi-valued target attributes
- Custom deprovisionning
- Custom filtering

# Getting attribute from another connector:
## Concatenate multiple email addresses from two source directories
```xml
<ManagementAgent Name="CorporateDirectory">
	<FlowRule xsi:type="FlowRule" Name="FR_proxyAddresses" Direction="Import">
		<SourceExpression>
			<Source xsi:type="Attribute" Name="mail" /> <!-- If no FromOtherConnector is specified, we assume the current one. -->
			<Source xsi:type="Attribute" Name="mail" FromOtherConnector="LegacyDirectory" />
			<Source xsi:type="MultiValueAttribute" Name="proxyAddresses" FromOtherConnector="LegacyDirectory" />
		</SourceExpression>
		<Target Name="proxyAddresses" ActionOnNullSource="Delete" />
	</FlowRule>
</ManagementAgent>
<ManagementAgent Name="LegacyDirectory">
	<FlowRule xsi:type="FlowRule" Name="FR_proxyAddresses" Direction="Import">
		<SourceExpression>
			<Source xsi:type="Attribute" Name="mail" FromOtherConnector="CorporateDirectory" />
			<Source xsi:type="Attribute" Name="mail" />
			<Source xsi:type="MultiValueAttribute" Name="proxyAddresses" />
		</SourceExpression>
		<Target Name="proxyAddresses" ActionOnNullSource="Delete" />
	</FlowRule>
</ManagementAgent>
```

# Filtering example:
```xml
<ManagementAgent Name="ad">
	<FilterForDisconnectionRule ObjectType="person"">
			<Conditions Operator="And">
				<Condition xsi:type="SourceValueMatch" Source="CSEntry" AttributeName="employeeId" Pattern="^0[0-9]{3}$" />
			</Conditions>
	</FilterForDisconnectionRule>
</ManagementAgent>
```
                                                                                                                
# Deprovision example:
```xml
<ManagementAgent Name="ad">

	<DeprovisionRule Name="DisableAndFlagDeletedAccount" Action="Disconnect">

		<!-- SetAttributeDeprovisionOption: Sets an attribute -->
		<Option xsi:type="SetAttributeDeprovisionOption" Name="MarkAsDeleted" Attribute="description" Message="Account disabled by MIM" />

		<!-- FlowRuleDeprovisionOption: Trigger a defined FlowRule. A MV attribute must contain the DN of the CSEntry. -->
		<Option xsi:type="FlowRuleDeprovisionOption" Name="UserAccountControl" MVAttributeContainingDN="ADDN" />

		<!-- MoveObjectDeprovisionOption: Rewrite DN as following: RDN + NewContainer -->
		<Option xsi:type="MoveObjectDeprovisionOption" Name="MoveToNewOU" NewContainer="OU=Disabled users,DC=ad2,DC=local" />

	</DeprovisionRule>

</ManagementAgent>
```

# Transform : PrefixSuffix example:
```
<ManagementAgent Name="CSV" >
	<FlowRule xsi:type="FlowRule" Name="FR_Group_description" Direction="Import">
		<SourceExpression>
			<Source xsi:type="Attribute" Name="ID">
				<Transforms>
					<Transform xsi:type="PrefixSuffix" Prefix="CN=" Suffix=",DC=CSV" />
				</Transforms>
			</Source>
		</SourceExpression>
		<Target Name="distinguishedName" ActionOnNullSource="None" />
	</FlowRule>
</ManagementAgent>
```