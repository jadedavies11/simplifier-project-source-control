### v2.8.0 STU2

Removed Resources
The following resources have been removed from the Wales FHIR Implementation Guide and fhir.r4.wales package.

These assets were marked as deprecated in release 2.6.0 and withdrawn in release 2.7.0

* .identifier slice gpClusterCode (DataStandardsWales-Organization)


WITHDRAWN Assets: <br>
The following assets have been marked as withdrawn in this release and have a lifecycle status of retired. These will no longer be maintained within the Wales FHIR Implementation Guide or Wales FHIR package and SHALL NOT be used for new or revised content.
They will be removed from the next release of the Wales FHIR Implementation Guide and fhir.r4.wales 2.9.0 package

* GPClusterCode naming system. Use WRTSClusterCode naming system instead.
* DataStandardsWales-UEC-MessageEvent code system. Any valid code system agreed with the receiving system can be used instead.
* MessageDefinition-DataStandardsWales-UEC-Arrival. Any valid message definition agreed with the receiving system can be used instead.
* MessageDefinition-DataStandardsWales-UEC-Discharge. Any valid message definition agreed with the receiving system can be used instead.
* MessageDefinition-DataStandardsWales-UEC-Triage. Any valid message definition agreed with the receiving system can be used instead.


Package:
* {{pagelink:Home/FHIR-Assets/Profile-Index.page.md,text:Profiles}}:
    * New Profiles
    * Changes to Profiles
        * DataStandardsWales-Organization
            * Updated version from 1.3.0 to 1.4.0
            * .identifier slice gpClusterCode. Removed slice
        * DataStandardsWales-Specimen
            * Updated version from 0.2.1 to 0.3.0
            * .container. Added Extension-DataStandardsWales-SpecimenContainerExpiry
    * Removed Profiles
* {{pagelink:Home/FHIR-Assets/Extension-Index.page.md,text:Extensions}}:
    * New Extensions
        * Extension-DataStandardsWales-SpecimenContainerExpiry
    * Changes to Extensions
    * Removed Extensions
* {{pagelink:Home/FHIR-Assets/CodeSystem-Index.page.md,text:CodeSystems}}:
    * New Code Systems
        * DataStandardsWales-RecordStatus
    * Changes to Code Systems
        * DataStandardsWales-GenderIdentity
            * Updated version from 1.0.2 to 1.0.3
            * .date. Changed to valid date
            * Removed trailing white space from code
        * DataStandardsWales-LocationType
            * Updated version from 0.1.0 to 0.2.0
            * Removed code for GP surgery
            * Added codes for GP surgery main and GP surgery branch
        * DataStandardsWales-OrganizationClassification
            * Removed trailing white spaces from code
        * DataStandardsWales-OrganizationSubclassification
            * Removed trailing white spaces from code
        * DataStandardsWales-UEC-ActivityType
            * Updated version from 1.0.1 to 1.0.2
            * Removed trailing white space from code
        * DataStandardsWales-UEC-MessageEvent
            * status. Updated to retired
            * .description. Updated to indicate that the resource is WITHDRAWN
    * Removed Code Systems
* {{pagelink:Home/FHIR-Assets/ValueSet-Index.page.md,text:ValueSets}}:
    * New Value Sets
        * DataStandardsWales-RecordStatus
    * Changes to Value Sets
    * Removed Value Sets
* {{pagelink:Home/FHIR-Assets/Naming-Systems,text:Naming Systems}}:
    * New Naming Systems
        * Namespace for LIMS1 TCL episode number identifier
        * Namespace for LIMS2 TCLe episode number identifier
    * Changes to Naming Systems
        * DataStandardsWales-GPCluster-Code
            * Withdrawn Naming System. Use DataStandardsWales-WRTS-Cluster-Code instead.
    * Removed Naming Systems
* {{pagelink:Home/FHIR-Assets/Message-Definition-Index.page.md,text:Message Definitions}}
    * New Message Definitions
    * Changes to Message Definitions
        * MessageDefinition-DataStandardsWales-UEC-Arrival
            * Removed HL7 extension structuredefinition-standards-status
            * .status. Updated to retired
            * .description. Updated to indicate that the resource is WITHDRAWN
        * MessageDefinition-DataStandardsWales-UEC-Discharge
            * Removed HL7 extension structuredefinition-standards-status
            * .status. Updated to retired
            * .description. Updated to indicate that the resource is WITHDRAWN
        * MessageDefinition-DataStandardsWales-UEC-Triage
            * Removed HL7 extension structuredefinition-standards-status
            * .status. Updated to retired
            * .description. Updated to indicate that the resource is WITHDRAWN
    * Removed Message Definitions
* {{pagelink:Home/Example-Index.page.md,text:Examples}}:
* Removed DataStandardWales from id, name, references and page links from all examples
    * New Examples
        * Example-Location-NPT
    * Changes to Examples
        * Example-AllergyIntolerance-Aspirin
            * .clinicalStatus.coding.display. Corrected display from active to Active
            * .verificationStatus.coding.display. Corrected display from unconfirmed to Unconfirmed
        * Example-AllergyIntolerance-Potato
            * .clinicalStatus.coding.display. Corrected display from active to Active
            * .verificationStatus.coding.display. Corrected display from unconfirmed to Unconfirmed
        * Example-AllergyIntolerance-Potato-SoftDelete
            * .verificationStatus.coding.display. Corrected display from Entered in error to Entered in Error
        * Example-Appointment-GenSurgery
            * .start. Updated time to instant
            * .end. Updated time to instant
        * Example-Bundle-Allergies-Degraded
            * Patient.communication.language.system. Updated system from UKCore-HumanLanguage to urn:ietf:bcp:47
        * Example-Bundle-MedicationList
            * Patient.identifier:nhsNumber.extension:nhsNumberVerificationStatus. Corrected display from Number present and traced to Number present & traced
        * Example-Encounter-EmergencyAdmission
            * .status. Corrected code finished to Finished
        * Example-Location-WardE
            * .partOf. Added Example-Location-NPT
        * Example-MedicationStatement-Atorvastatin-Discharge
            * Removed trailing white spaces from code
        * Example-MedicationStatement-Bendroflumethiazide-Inpatient
            * Removed trailing white spaces from code
        * Example-MedicationStatement-DurogesicDTrans-Inpatient
            * .medicationCodeableConcept.coding.display. Changed to Durogesic DTrans 25micrograms/hour transdermal patches
            * .medicationCodeableConcept.text. Changed to Durogesic DTrans 25 micrograms/hour transdermal patches - Apply one patch every 72 hours
        * Example-MedicationStatement-Enbrel-Outpatient
            * .text.status. Removed duplicate end tag
        * Example-Observation-ACVPU
            * id. Added Example-Observation-ACVPU
        * Example-Observation-BloodPressure
            * id. Added Example-Observation-BloodPressure
        * Example-Observation-BodyTemperature
            * id. Added Example-Observation-BodyTemperature
        * Example-Observation-Height
            * id. Added Example-Observation-Height
        * Example-Observation-RespiratoryRate
            * id. Added Example-Observation-RespiratoryRate
        * Example-Observation-Weight
            * id. Added Example-Observation-Weight
        * Example-Patient-AliceJones
            * identifier:nhsNumber.extension:nhsNumberVerificationStatus. Updated display from Number present and traced to Number present & traced
            * .communication.language.system. Updated Code System from UKCore-HumanLanguage to urn:ietf:bcp:47
        * Example-Patient-HaroldJames
            * .communication.language.system. Updated Code System from UKCore-HumanLanguage to urn:ietf:bcp:47
         * Example-Patient-PeterPiper
            * identifier:nhsNumber.extension:nhsNumberVerificationStatus. Updated display from Number present and traced to Number present & traced
        * Example-Questionnaire-GrowthChartCondition
            * .type. Corrected value
        * Example-QuestionnaireResponse-GrowthChartCondition
            * .authored. Corrected value
        * Example-WelshClinicalPortal-growth-chart-bundle
            * Bundle entries re-ordered to meet profile standards
    * Removed Examples

Guide:

* General improvements to IG that include fixing spelling mistakes, correcting grammatical errors and formatting, and correcting hyperlinks
* Added new pages to outline the Code Systems created in this release
* Added new pages to outline the Examples created in this release, and updated example links on relevant profile pages
* Added new pages to outline the Extensions created in this release
* Added new pages to outline the Value Sets created in this release
* Restructured and extended scope of Release Notes
* Updated Care Documents guidance to clarify use cases
* Updated Example Index with amended example links, new examples, and additional warnings regarding use
* Update Guide pages with amended example links
* Updated Profile pages with amended example links
* Updated DataStandardsWales-Organization profile page to align narrative content with profile changes
* Updated Specimen Profile page with added Must Support element and Extension link, and removed duplicated example links
* Updated Version Control and Ballot Process page with current status definitions