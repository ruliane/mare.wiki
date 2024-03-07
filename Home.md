# Project Description
FIM/MIM R2 MA Rules Extension Framework (hereafter FIM.MARE) is a framework for use with Management Agents in Forefront Identity Manager 2010 R2 (FIM2010 R2) or Microsoft Identity Manager 2016 (MIM2016). 

It enables FIM administrators to, declaratively, create advanced flow rules with a vast number of transform functions and even conditions for FIM2010 R2. This framework can be used as a replacement for Synchronization Rules (SR's) or as a supplement to these by using the FIM Synchronization Service to setup the advanced rules.

FIM.MARE reads declared flow rules from an XML configuration file which contains information about the management agent rules available.


# Differences from the original project ([sorengranfeldt/mare](https://github.com/sorengranfeldt/mare))
This fork implements the following improvements:
- Ability to get attributes from multiple connectors
- Support for multi-valued target attributes
- Custom deprovisionning
- Custom filtering (based on conditions, similarly to Transforms)
- New "Transforms": PrefixSuffix, MultiValueAnd and MultiValueOr
- New "Conditions": IsBitSetCondition and IsBitNotSetCondition


# Getting attribute from another connector
## Description
This fork brings the ability to fetch attributes from multiples Connector Spaces at the same time, and merge them into a single attribute. This is achieved by adding a _FromOtherConnector_ attribute to a [Source](https://github.com/sorengranfeldt/mare/wiki/flow-rule#source-element) element.
If FromOtherConnector is not specified, the value is read from the current synchronizing connector.
## Examples
### Concatenate multiple email addresses from two source directories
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

### List originating connectors
A value is included only if a connector is present in the specified Connector Space. In the following example, the _description_ attribute will contain the list of CS the MVEntry is originating from.
```xml
<ManagementAgent Name="CorporateDirectory">
	<FlowRule xsi:type="FlowRule" Name="FR_descriptions" Direction="Import">
		<SourceExpression>
			<Source xsi:type="Constant" Value="Account present in Corporate directory" />
			<Source xsi:type="Constant" Value="Account present in Legacy directory" FromOtherConnector="LegacyDirectory" />
		</SourceExpression>
		<Target Name="descriptions" ActionOnNullSource="Delete" />
	</FlowRule>
</ManagementAgent>
<ManagementAgent Name="LegacyDirectory">
	<FlowRule xsi:type="FlowRule" Name="FR_descriptions" Direction="Import">
		<SourceExpression>
			<Source xsi:type="Constant" Value="Account present in Corporate directory" FromOtherConnector="CorporateDirectory" />
			<Source xsi:type="Constant" Value="Account present in Legacy directory" />
		</SourceExpression>
		<Target Name="descriptions" ActionOnNullSource="Delete" />
	</FlowRule>
</ManagementAgent>
```

# Custom filtering

Custom filtering is achieved with the `FilterForDisconnectionRule` tag. It contains `Conditions`, as you can do within `FlowRules`.

## Attributes
`FilterForDisconnectionRule` has two attributes:
* `ObjectType`: specifies the object class for which you want apply the disconnect rule.
* `Description`

## Child nodes
`FilterForDisconnectionRule` contains one node:
* A single [`Conditions`](https://github.com/sorengranfeldt/mare/wiki/Conditions) block.

## Example
```xml
<ManagementAgent Name="ad">
	<FilterForDisconnectionRule ObjectType="person">
			<Conditions Operator="And">
				<Condition xsi:type="SourceValueMatch" Source="CSEntry" AttributeName="employeeId" Pattern="^0[0-9]{3}$" />
			</Conditions>
	</FilterForDisconnectionRule>
</ManagementAgent>
```

# Deprovisionning

## Attributes
Custom actions can be specified when a an object is disconnected.
`DeprovisionRule` has two attributes:
* `Name`: The name of the deprovision rule.
* `Action`: _Disconnect_, _Delete_ or _ExplicitDisconnect_. This specifies the final action. Defaults to _Disconnect_.

## Child nodes
A `DeprovisionRule` contains one or more `Option`. Each `Option` defines an action taken when deprovisionning.
The options can be of three xsi:type:

1. `SetAttributeDeprovisionOption`:
Use this option to push a custom attribute when deprovisionning.

* _Name_ : The name of the option. Not really useful.
* _Attribute_ : The attribute you want to write to.
* _Message_ : The value you want to push.

2. `FlowRuleDeprovisionOption`:
Use this option to trigger a FlowRule.
To use this option, you must first import in a metaverse attribute the Distinguished Name of the Connector Space object.

* _Name_: The name of the FlowRule you want to trigger.
* _MVAttributeContainingDN_: The Metaverse attribute in which you have populated the DN of the CSEntry. This is mandatory.

3. `MoveObjectDeprovisionOption`:
Use this option to move an object to a specific container. This is often used to move AD objects in a "Recycle Bin" OU.
* _Name_: Name of the option. Not really useful.
* _NewContainer_: The container you want to move objects to.

## Example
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

# Transforms
The following Transforms have been added to [original FIM.MARE Transforms](https://github.com/sorengranfeldt/mare/wiki/Transforms).

## PrefixSuffix
Add a static string at the beginning and/or at the end of the attribute.
### Example
```
<ManagementAgent Name="CSVExport" >
	<FlowRule xsi:type="FlowRule" Name="FR_distinguishedName" Direction="Import">
		<SourceExpression>
			<Source xsi:type="Attribute" Name="ID">
				<Transforms>
					<Transform xsi:type="PrefixSuffix" Prefix="CN=" Suffix=",DC=localdomain" />
				</Transforms>
			</Source>
		</SourceExpression>
		<Target Name="distinguishedName" ActionOnNullSource="None" />
	</FlowRule>
</ManagementAgent>
```

## MultiValueOr and MultiValueAnd
Use one of these transforms to compute a binary AND or a binary OR between several boolean values.
Currently, these transforms can only be used on a Target.
Only valued attributes are operated (ie. empty values are equivalent to be False/0).
### Example
You want to activate one's account only after he completed two surveys:
```
<ManagementAgent Name="HRDB" >
	<FlowRule xsi:type="FlowRule" Name="FR_AccountEnabled" Direction="Export">
		<SourceExpression>
			<Source xsi:type="Attribute" Name="UserHasCompletedSecuritySurvey" />
			<Source xsi:type="Attribute" Name="UserHasCompletedHRSurvey" />
		</SourceExpression>
		<Target Name="AccountEnabled" ActionOnNullSource="SetDefault" DefaultValue="False">
			<Transforms>
				<Transform xsi:type="MultiValueAnd" />
			</Transforms>
		</Target>
	</FlowRule>
</ManagementAgent>
```
# Conditions
The following Conditions have been added to [original FIM.MARE Conditions](https://github.com/sorengranfeldt/mare/wiki/Conditions).

## IsBitSetCondition
This condition type can be used to limit the scope of a flow rule to a objects where the specified bit is set to 1.
The attribute 'AttributeName' holds the name of the attribute to check. The attribute 'BitPosition' holds the position of the bit to check, starting from the right.

### Example
```
<FlowRule Name="UserAccountControl" Direction="Export" xsi:type="FlowRule">
	<Conditions Operator="And">
		<Condition xsi:type="IsBitNotSetCondition" Source="CSEntry" AttributeName="userAccountControl" BitPosition="2" />
	</Conditions>
	<SourceExpression>
		<Source xsi:type="Constant" Value="Account disabled" />
	</SourceExpression>
	<Target Name="Description" ActionOnNullSource="None" />
</FlowRule>
```

## IsBitNotSetCondition
This condition type can be used to limit the scope of a flow rule to a objects where the specified bit is set to 0.
The attribute 'AttributeName' holds the name of the attribute to check. The attribute 'BitPosition' holds the position of the bit to check, starting from the right.

### Example
```
<FlowRule Name="UserAccountControl" Direction="Export" xsi:type="FlowRule">
	<Conditions Operator="And">
		<Condition xsi:type="IsBitSetCondition" Source="CSEntry" AttributeName="userAccountControl" BitPosition="2" />
	</Conditions>
	<SourceExpression>
		<Source xsi:type="Constant" Value="Account enabled" />
	</SourceExpression>
	<Target Name="Description" ActionOnNullSource="None" />
</FlowRule>
```
