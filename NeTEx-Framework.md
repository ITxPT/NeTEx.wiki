# NeTEx Data Organization

In a NeTEx XML Document, NeTEx data is organized within containers known as **VERSION FRAMEs**. These version frames serve as structured repositories for various types of related data elements within specific functional areas.

## Types of VERSION FRAMEs

1. **SERVICE FRAME**: This frame encompasses data related to the transport network, including:
   - **SCHEDULED STOP POINT**
   - **LINE**
   - **ROUTE**
   - Other relevant elements

2. **TIMETABLE FRAME**: Specifically designed for data related to **SERVICE JOURNEYs** that make up a timetable.

3. **SERVICE CALENDAR FRAME**: Contains **DAY TYPEs** and other elements that define temporal conditions applicable to other data elements.

4. **COMPOSITE FRAME**: This frame allows you to group other frames, although nesting of frames is not supported. Within a specific frame, elements of different types (e.g., stops, lines, journeys) are organized under specific tags, often named in the plural form of the content element (e.g., **scheduledStopPoints** for **SCHEDULED STOP POINT** elements).

5. **GENERAL FRAME**: This versatile frame can contain elements of any type in any order.

## Data Consistency and Validity

It's important to maintain data consistency and coherence within a given frame. Additionally, all data within a frame is subject to any **VALIDITY CONDITIONs** associated with that frame.

## Example
Here's an example of a simple  [[SERVICE FRAME]] containing a [[LINE]]  and two [[SCHEDULED STOP POINTS]].
```
  <ServiceFrame version="1.0" id="epd:UK:myb:ServiceFrame_UK_PI_NETWORK:Line_3:myb" 
 			dataSourceRef="myb:Mybus" responsibilitySetRef="myb:tariffs">
 		<Name>Netwrok elements for Mybus Line 3</Name>
 	        <TypeOfFrameRef ref="fxc:UK:DFT:TypeOfFrame_UK_PI_NETWORK:FXCP" versionRef="fxc:v1.0"/>
		<codespaces>
			<CodespaceRef ref="naptStop_data"/>
		</codespaces>
		<prerequisites>
			<ResourceFrameRef version="1.0" 
					ref="epd:UK:MYBUS:ResourceFrame_UK_PI_COMMON:MYBUS:myb"/>
		</prerequisites>
		<!--==== LINEs ==== -->
		<lines>
			<Line version="1.0" id="myb:Line_3">
				<Name>Mybus 3</Name>
				<Description>Alpha - -Gamma</Description>
				<PublicCode>3</PublicCode>
				<PrivateCode type="noc_data">METR_1</PrivateCode>
				<OperatorRef version="1.0" ref="noc:MYBUS">137122</OperatorRef>
				<LineType>local</LineType>
				<PaymentMethods>cash</PaymentMethods>
			</Line>
		</lines>
		<!--==== STOP POINTs ==== -->
		<scheduledStopPoints>
			<ScheduledStopPoint version="naptStop:any" id="naptStop:4400CY0037">
				<Name>Alpha</Name>
				<TopographicPlaceView>
					<TopographicPlaceRef versionRef="nptg:any" ref="nptgLocality:E0056633"/>
					<Name>Barchester</Name>
					<QualifierName>Barsetshire</QualifierName>
				</TopographicPlaceView>
			</ScheduledStopPoint>
			<ScheduledStopPoint version="naptStop:any" id="naptStop:4400CY0038">
				<Name>Beta</Name>
				<TopographicPlaceRef versionRef="nptg:any" ref="nptgLocality:E0056633"/>
			</ScheduledStopPoint>
			<ScheduledStopPoint version="naptStop:any" id="naptStop:4400CY0039">
				<Name>Gama</Name>
				<TopographicPlaceRef versionRef="nptg:any" ref="nptgLocality:E0056633"/>
			</ScheduledStopPoint> 
		</scheduledStopPoints>
	</ServiceFrame>
```
## Transmodel Definition

A **Transmodel** is defined as a collection of **VERSIONs** that all reference the same **DATA SOURCE** and pertain to the same **TYPE OF FRAME**. It's important to note that a **FRAME** may be constrained by specific **VALIDITY CONDITIONs**.

## Specific Frame Types

| Frame Type              | Description                                         |
|-------------------------|-----------------------------------------------------|
| CompositeFrame          | Container for grouping other frames.                |
| ResourceFrame           | Common elements such as Organisations and Responsibility Sets. |
| SiteFrame               | Elements defining the places relevant to the transport network. |
| ServiceFrame            | Elements defining the transport network.           |
| TimeTableFrame          | Elements making up a timetable.                    |
| FareFrame               | Elements defining transport Fare Products and Prices. |
| ServiceCalendarFrame    | Contains DayTypes and other temporal conditions.   |
| GeneralFrame            | Can contain any element in any order.              |

## Further Points

### Organizing Frames

Frames may have dependencies on other frames. Key points regarding frame organization include:

- Frames of any type can appear in any order within a [NeTEx XML document](#netex-xml-document).
- Multiple instances of the same type of frame may exist within a [CompositeFrame](#compositeframe).

### Frame Defaults

Frames can have various default values that apply to all their content elements unless overridden individually. For example, defaults can include the [Codespace](#codespace) and the currency used for financial amounts. Frames may also be classified with a [TypeOfFrame](#typeofframe), which is useful for indicating the specific [NeTExProfile](#netexprofile) being used.

## Tips & Hints

- It's recommended to place default values on the frame rather than repeating them for each individual element.
- Consider specifying an overall [ValidityCondition](#validitycondition), typically a specific [ValidBetween](#validbetween) condition on a [CompositeFrame](#compositeframe), to indicate that all the data within it is subject to the same condition. Note that this overall frame condition should not be confused with any **contentValidityConditions** for the frame, as these declare shared conditions used by multiple specific elements within the frame, but do not necessarily apply to all elements in the frame.
