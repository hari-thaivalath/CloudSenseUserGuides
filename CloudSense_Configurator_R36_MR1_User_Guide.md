# CloudSense Configurator User Guide
## R36 Maintenance Release 1

**June 2023**

**Commercial in Confidence**
**For authorised recipients only**

Copyright © 2023 CloudSense
www.cloudsense.com

---

Configurator
UserGuideR36MaintenanceRelease1
June2023
CommercialinConfidence
Forauthorisedrecipientsonly
Copyright©2023CloudSense
www.cloudsense.com
June2023
Contents
1Installation andSetup 2
1.1BeforeInstallingConfigurator .....................................2
1.1.1EnablingQuotes.........................................2
1.1.2ObjectGraph Installation ....................................2
1.1.3CSUtilitiesInstallation .....................................2
1.2InstallingConfigurator ..........................................2
1.3AfterinstallingConfigurator ......................................2
1.3.1CustomSettings.........................................2
1.3.2Pagelayouts...........................................8
1.4CustomfieldsonConfigurator ObjectsConsiderations .......................9
1.5Configurator Post-install script.....................................9
1.5.1DeletionofConfigurator Assetsdocuments .........................9
1.5.2CSConfigurator AsyncTaskCleanupSchedulable .....................9
1.6Configurator onCustomDomain(MyDomain)Orgs........................10
1.7Post-install actions............................................10
2ThekeyfeaturesofConfigurator 11
2.1ProductCategories............................................11
2.1.1Creatinganewproductcategory...............................11
2.1.2ProductCategorydetailspage................................13
2.2ProductDefinitions............................................14
2.2.1Creatinganewproductdefinition..............................14
2.2.2Compilation ofProductDefinitions ..............................18
2.2.3Continuous versioningofProductDefinitions........................19
2.3AttributeDefinitions ...........................................20
2.3.1CreateanewAttributeDefinition...............................20
2.3.2Description ofthefields....................................21
2.3.3CustomValidationConsideration ...............................24
2.3.4Referencing theAttributeDefinition.............................24
2.4Attributedefinitiontypesexplained..................................29
2.4.1Attributedefinitiontype-Calculation ............................29
2.4.2Attributedefinitiontype-Checkbox.............................31
2.4.3Attributedefinitiontype-Date................................31
2.4.4DateDatatypeconsiderations ................................31
2.4.5Attributedefinitiontype-Lookup...............................35
2.4.6Attributedefinitiontype-RadioButton...........................38
2.4.7Attributedefinitiontype-RelatedProduct.........................39
2.4.8Attributedefinitiontype-Selectlist.............................40
2.4.9Attributedefinitiontype-TextDisplay............................40
2.4.10Attributedefinitiontype-UserInput.............................40
2.4.11Attributedefinitiontype-Displayvalue...........................41
2.4.12Attributedefinitiontype-MultiselectList..........................42
2.4.13Attributedefinitiontype-PackageSlot...........................42
2.4.14Attributedefinitiontype-PackageLineItem........................42
2.5Rules,PredicatesandActions.....................................42
2.5.1Rules...............................................42
2.5.2Predicates ............................................46
2.5.3Actions..............................................49
2.5.4Actiontypesexplained.....................................52
2.6ObjectMappings,LookupConfigs,andLookupQueries......................58
2.6.1ObjectMappings ........................................58
2.6.2LookupConfig..........................................61
2.6.3LookupQueries.........................................66
2.7CascadeDeleteofProductMetadata.................................78
3OtherfeaturesofConfigurator 80
3.1Pricing...................................................80
3.1.1Attributebasedpricing.....................................80
3.1.2Rulebasedpricing.......................................81
3.1.3Lookupquerybasedpricing..................................81
3.2ModelDiscounts.............................................82
3.2.1DataModel-Attribute.....................................82
3.2.2BasketSummaryPage.....................................84
3.3ProductLevelDiscount.........................................85
3.3.1Implementation .........................................85
3.3.2Pricing-related fields......................................85
3.3.3Discount-bearing lineitems..................................88
3.3.4Basketpagediscountpresentation ..............................88
3.3.5Supportoffsetinthediscountcalculation ..........................90
3.3.6JSDiscountCalculator(API)..................................90
3.3.7ProductBasketsupportforcalculationofIntermediate DiscountResults.......92
3.3.8SupportforparallelDiscounting ...............................93
3.4AttributeLevelDiscount........................................94
3.4.1Supportforinittypediscounts...............................95
3.4.2Versioningofthediscountsfield...............................95
3.5Charges..................................................96
3.5.1Chargesfield...........................................96
3.5.2Definingcharges........................................98
3.5.3Discounting charges......................................98
3.5.4Pricingstatus..........................................98
3.6BasketLevelCharges..........................................99
3.7Daterange................................................99
3.7.1Createadaterange.......................................99
3.8EligibilityRules..............................................100
3.8.1Eligibilityrulecriteria......................................100
3.9Offers...................................................101
3.9.1Creatinganoffer.........................................102
3.9.2Usingtheoffer..........................................103
3.9.3Offercompilation forbettercloneperformance .......................103
3.9.4APIimprovements forbetteroffercloningperformance .................103
3.10Import/Export ...............................................104
3.10.1UsingJSON............................................104
3.10.2UsingtheXMLadvancedimport/exportwizard......................105
3.11Multilingual support...........................................106
3.11.1Prerequisites ...........................................106
3.11.2Scopeoftranslation.......................................106
3.11.3Translation ............................................107
3.12Permissions ................................................109
3.12.1Restrictaccess:Profilepermissions onproductcategoriesorproductdefinitions ..109
3.12.2Removeprofilepermission ...................................109
3.13PackagesandPromotions .......................................109
3.14LocaleSupport..............................................111
3.15AsyncTasksimplementation ......................................112
3.16Notifications onsignificantConfigurator events...........................112
3.16.1PublishedMessages ......................................112
3.16.2Writingamessagesubscriber.................................112
3.16.3Registering amessagesubscriberclass...........................113
3.16.4Filteringmessagesforyoursubscriber............................113
3.16.5Publishingyourownmessages................................114
3.16.6Configurator messagesandtheirpayloadstructures ...................114
3.17Supportforremoterevalidation ....................................121
3.18Accessibility features..........................................122
3.19IntegrationofProductConfiguration Upgrader...........................122
3.20Storeconfiguration deltaforexistingconfigurations ........................124
3.20.1MakestoreConfigurationDelta aninstancevariable....................124
4LayoutsandScreenflows 125
4.1Layouts..................................................125
4.1.1LayoutConfiguration screen..................................126
4.1.2Description ofthefields....................................126
4.1.3Orderingselectlistsandradiobuttons............................127
4.1.4Otherlayoutfeatures......................................127
4.2Screenflows ................................................128
4.2.1EnhancedScreenflow selection................................129
4.3Baskets..................................................135
4.3.1ProductBasketDetailPage..................................136
4.4WorkingwithBaskets..........................................136
4.4.1EditBasket............................................137
4.4.2DeleteBasket..........................................137
4.4.3MassoperationsonConfigurations ..............................137
4.5ProductConfiguration ..........................................137
4.5.1LightningUIsupport......................................138
4.5.2ChunkedSavingandLoadingofProductconfiguration ..................139
4.5.3LoadingofProductconfigurations thatutilizealargenumberofdifferentProduct
Definitions ............................................140
4.5.4CreatingaProductandaddingittothebasket.......................140
4.6CreatinganewProductConfiguration ................................140
4.7Editingconfiguredproducts......................................140
4.7.1Editingchildconfigurations ..................................141
4.8DeletingConfigured Products.....................................141
4.8.1DeletingchildConfigurations .................................141
4.9EditingthequantityofConfigured Products.............................142
4.9.1EditingthequantityofChildConfiguration .........................142
4.10Cloningproductconfigurations ....................................142
4.10.1CloningchildConfigurations ..................................142
4.10.2PreservingaddedRelatedProductwhenConfiguration editiscancelled.......143
4.10.3DynamicQueryExclusionfields................................143
4.11Batchjobs.................................................144
5$References 146
5.1$Config..................................................146
5.2$Opportunity ...............................................146
5.3$Linked..................................................146
5.4$Parent..................................................147
5.5$Lookup..................................................148
5.6$Today...................................................148
5.7$Name...................................................148
5.8$Count...................................................148
5.9$Screenflow.md .............................................149
5.10$Round..................................................149
5.10.1RoundingMethods.......................................149
5.11$Package .................................................150
5.12$PackageSlot ...............................................150
6Configurator CrossDomainJSAPI 151
6.1Usecaseforcommunication fromaniframeandexamplecode.................151
6.2Usecaseforcommunication fromapop-upandexamplecode.................152
6.3ListofmethodsavailableinCSMSGobject..............................153
6.3.1CSMSG.getAttribute(attrRefId, successCallback, errorCallback); .............153
6.3.2CSMSG.getAttributeFieldValue(attrRefId, fieldName,successCallback, errorCallback); 153
6.3.3CSMSG.getConfigurationField(cfgRefId, fieldName,successCallback, errorCallback); 154
6.3.4CSMSG.setAttribute(attrRefId, value,successCallback, errorCallback); .........154
6.3.5CSMSG.setAttributeFieldValue(attrRefId, fieldName, value,successCallback, error-
Callback);.............................................154
6.3.6CSMSG.setConfigurationField(cfgRefId, fieldName,value,successCallback, errorCall-
back);...............................................155
7Enhancedcontrolfornavigationinproductconfiguration 156
7.1Possiblecombinations ..........................................156
7.2Specialconsideration ..........................................156
7.3Implementation example........................................156
8JSONattachments storageforAttributedata 159
9Configurator PageCustomization (JavaScript, CSS,HTML,Apex) 161
10Externalized Configuration Storage 162
10.1EnablingExternalized Configuration Storage............................162
10.2SourceofTruthfield...........................................162
10.3CurrentReplication Statusfield....................................163
10.4Replication Modefield..........................................164
10.5Replication ApexAPI..........................................164
10.6Dehydrated Configurations .......................................165
10.7Configurator ServiceDataSourceConfiguration ..........................166
11Glossary 167
WelcometotheCloudSense Configurator UserGuide.
ThisguideisdividedintodifferentsectionstoenabletheUsertoeitherquicklyfindacertaintopicoreasily
followtheinstructions whenfirstusingConfigurator. Theinformation inthisdocumentisbasedonthe
Configurator version36.5.
Byconfiguring oneormoreproductsthatarecreatedanddefinedinCloudSense Configurator, acustomer
ordercanbecreated(specified). GiventheoptionschosenbytheUser,theconfiguration canbeusedto
produceaquotationonthepriceofaproduct,placeanorder,generatedataforproductdelivery,passdata
toafinancesystem,and/orfeedintoacustomprocess.
Thisdocumentaimstooutlinetherelationships betweenthedifferentpartsoftheConfigurator, aswellas
itscapabilities.
1InstallationandSetup
PackageinstallationandupgradeshouldbeperformedbyaUserwiththe‘SystemAdministrator’ profile.
Userswithotherprofilesmaynothavetheprivilegesrequiredbytheinstallationprocess,andthiscanresult
inunexpected outcomes.
1.1BeforeInstallingConfigurator
Prerequisites forConfigurator:
•ObjectGraph package,latestversion
•CSUtils,seeReleaseNotesforexactversion
1.1.1EnablingQuotes
EnsurethatQuotesareenabledbeforeinstallingtheConfigurator package.
ForClassic,navigatetoSetup>AppSetup>Customize>Quotes;forLightningExperience, navigateto
FeatureSettings>Sales>Quotes>QuoteSettings,thenfollowthesesteps:
1.ClickonSettings
2.TickEnableQuotes
3.ClicktheSavebutton
4.TickOpportunity Layout(s)
5.TickAppendtousers’personalrelatedlistcustomization
6.ClickSave
1.1.2ObjectGraphInstallation
TheConfigurator packagedependsonObjectGraph. BeforeinstallingorupgradingConfigurator, verifythe
installedversionofObjectGraph andmakesurethelateststableversionisinstalled.
1.1.3CSUtilitiesInstallation
Configurator isdependent ontheCSUtilitiespackage.BeforeinstallingorupgradingtheConfigurator,
verifytheinstallationofCSUtilitiesandmakesureitmeetstheminimumversionrequirements.
1.2InstallingConfigurator
UsetheURLprovidedintheReleaseNotestoinstallthelatestversionofConfigurator.
1.3AfterinstallingConfigurator
1.3.1CustomSettings
SomeCustomSettingsmustbeadjustedmanuallyafterinstallationiftheydon’texistfromapreviousin-
stallation:
1.ForClassic,navigatetoSetup>AppSetup>Develop>CustomSettings;ForLightning(LE),navigate
toSetup>CustomCode>CustomSettings
2.ClickManage(locatednexttotheConfiguration Optionslink)
3.ClickthetopmostNewbutton
4.Makesurethefollowingcheckboxes areticked:
•DisplayLoadingOverlay
•DisplayRecurringInvoiceAmount
•DisplayTotalContractValueColumn
5.ClickSave
6.ReturntoCustomSettingsandclickManagenexttotheConfigurator Compatibility Settings
7.ClickthetopmostNewbutton
8.MakesuretheEnableDynamicLookupQueriescheckboxisticked
9.ClickSave
ThefollowingimagecapturesConfigurator customsettings(Configurator Options):
ThedefinitionofConfigurator Optionscapturedintheimageabove:
OptionDefinition
Copy
op-
por-
tu-
nity
con-
fig-
u-
ra-
tions
owner
to
con-
fig-
u-
ra-
tions
(dep-
re-
cated)Propertynotinuse.
Disable
Cas-
cade
Delete
(dep-
re-
cated)Propertynotinuse.
Disable
Trig-
gersIfticked,Configurator triggerswillbedisabledandConfigurator willnotworkproperly.Keepitunticked.
Display
Load-
ing
Over-
layIfticked,duringtheconfiguration process,anoverlayisdisplayedontheentireconfiguration screen
thuspreventingusersfromchangingvaluesuntilcalculations aredone.Keepitticked.
Display
Re-
cur-
ring
In-
voice
AmountIfticked,theBasketSummaryPagewillshowanadditionalcolumn(RecurringInvoiceAmount)inthe
Configured Productssection.
Display
To-
tal
Con-
tract
Value
Col-
umnIfticked,theBasketSummaryPagewillshowanadditionalcolumn(TotalContractValue)inthe
Configured Productssection.
OptionDefinition
Enable
De-
bug
Log-
gingIfticked,debuglogswillbemadeavailabletoCSsupport.DonotuseinProductionasitmayconsume
alotofprocessortime.Keepitunticked.
Enable
Info
Log-
gingIfticked,infologswillbemadeavailabletoCSsupport.DonotuseinProductionasitmayconsumea
lotofprocessortime.Keepitunticked.
Enable
Log-
ging
to
Doc-
u-
mentsIfticked,thelogswillbeprovidedintheformofadocument.DonotuseinProductionasitmay
consumealotofprocessortime.Keepitunticked.
Enable
SOQL
Log-
gingPropertynotinuse.
Enable
Warn-
ing
Log-
gingIfticked,warninglogswillbeavailabletoCSsupport.Donotuseinproductionasitmayconsumealot
ofprocessortime.Keepitunticked.
Enable
log-
ging
in
browserIfticked,theJSConsolewillshowtheexecutionofrulesandcalculations. Thispropertycomesquite
handyforProductDesignerswhendebuggingaconfiguration. Keepitunticked.
Enable
log-
ging
to
databasePropertynotinuse.
Loading
Over-
lay
Time-
outTimeoutfortheloadingindicatorinmilliseconds. ThedefaultValueis1,000milliseconds (onesecond).
Useincombination withtheDisplayLoadingOverlay.
Multi
lin-
gual
Sup-
portPropertynotinuse.RefertosectionMultiLingualSupport.
OptionDefinition
Show
List
Price
and
Dis-
count
AmountIfticked,theBasketSummaryPagewillshowadditionalsub-columns (ListPrice,DiscountandSales
Price)inbothNonRecurring chargeandRecurringChargeColumnswithintheConfigured Products
section.
Show
Rate
Line
Items
In
Sep-
a-
rate
Col-
umnIfticked,theBasketSummaryPagewillshowanadditionalcolumn(Rate)reservedforRateLineItems
alone.Ifnotticked,theRateLineItemsareshownamongNon-Recurring chargeandRecurringCharge
ColumnswithintheConfigured Productssection.
Log
Sink
im-
ple-
men-
ta-
tion
classThenameofthecustomclassthatimplements thecscfga.Log.Sink interface.LogSinkclassenables
debugloggingfromtheConfigurator packageintothelocaldebuglogs,viewablebyalocalorg
administrator. ThenameoftheclassneedstobeenteredintotheConfigurator Optionscustomsetting
named‘LogSinkimplementation class’.
Force
the
Light-
ning
Ex-
pe-
ri-
ence
UIOverridestheUIdetection.Ifticked,the‘editconfiguration’ screenwillbeloadedwiththeLightning
Experience UI,regardlessofthesurrounding UIandregardlessofwhetherSalesforceLightningEdition
isenabledornot.
LogSink
Logsgeneratedbymanagedpackagesarenotvisibletoregularusers.Toworkaroundthisfact,Configura-
torhasanoptionnottologdirectlytotheplatform(resultinginahiddenoutput),buttodelegatetheactual
loggingtoaclassinthelocalnamespace, theoutputofwhichwillbevisibletoregularusers.
ThelogsfromtheConfigurator packageareusefulintroubleshooting.
1.Createalocalclassthatimplements thecscfga.Log.Sink interfaceandimplementalogMessage()
method,e.g.:
global class LogSink implements cscfga.Log.Sink {
global void logMessage(LoggingLevel level, String message) {
System.debug(level, message);
}
}
2.EnterthenameoftheLogSinkclassintotheConfigurator Optionscustomsettingnamed“LogSink
implementation class”.
Suppressfirstrulesrunonconfigedit
AssumingthatallProductConfiguration changesareexecutedwithinatrustedenvironment andthatthe
Configuration statusandattributevaluesareconsistent, theinitialroundofrulesexecutioncanbesup-
pressedintheUXEngine.ThiswillresultinashortertimefromthemomentanexistingConfiguration is
clickedforeditingtothetimewhentheUserInterfacebecomesreadyforinteractionwiththeUser.
Thebehaviourcanbeenabledbytickingthe“Suppressfirstrulesrunonconfigedit”CheckboxintheCon-
figuratorCompatibility Settingscustomsettings.PleasenotethatSelectListsandRadiobuttonswillnot
beconstrained onEditiftheSuppressRulesoptionisenabled.Furthermore, infoandwarningmessages
(fromDisplayInfoMessageandMarkConfiguration Invalid)willnotbeshown.
1.3.2Pagelayouts
EdittheOpportunity detailpage
Toeditthis,opentheOpportunity objectandselectthePageLayoutwheretheHighlightsPanelandInter-
actionLogaretickedbydefaultinLayoutProperties
GotoSetup>Opportunities forClassicandSetup>ObjectsManager>Opportunity forLightning
1.ClicktheEditLayoutlinkatthetopofthepage
2.DraganddropProductBasketstothelayout
3.EdittheProductBasketsrelatedlistsaccordingtoyourneedsandwishes.
4.Savechanges.
IfthereisaProductBundlesrelatedlistaddedtothelayout,removeasitisdeprecated.
EditPageLayout–ProductCategory
TheProductCategorypagelayout(whereaUsercanaddfields,buttons,relatedlistsorVisualforce pages,
eventhosethatarenotavailablebydefault)canbeeditedthroughsetup.
GotoSetup>AppSetup>Create>Objects>ProductCategoryforClassic.ForLightning,gotoSetup
>ObjectManager>ProductCategory.ScrolldowntothePageLayoutssectionandclickontheEditlink
nexttotheProductCategoryLayout.
DraganddropFields,Buttons,Visualforce PagesorRelatedListstothelayoutifnecessary.Savechanges.
EditPageLayout–Predicates
ThePredicatespagelayout(layoutoffields,buttons,relatedlistsorVisualforcepages)thatarenotavailable
bydefault,canbeeditedthroughsetup.GotoSetup>AppSetup>Create>Objects>Predicatesfor
Classic.ForLightning,gotoSetup>ObjectManager>Predicates. ScrolldowntothePageLayouts
sectionandclickontheEditlinknexttothePredicateLayout.
Toaddfields,draganddropProductCategory,AttributeDefinition,andSubjecttothePredicatedetail
page.
1.4CustomfieldsonConfiguratorObjectsConsiderations
ProductdesignersshouldnotcreatelocalfieldswiththesameAPInameastheexistingpackagedfields
(withouttheprefix,naturally)fortworeasons:
•twofieldswithsamenamescreateclutterandconfusionforUsers
•itisaplatformlimitationwhichcannotbeworkedaroundintheConfigurator package
Theresultofhavingtwofieldswithsamenames(onewithaprefixandtheotheronewithout)canbeas
benignasgettingawrongfieldvalueornovalueatall(incaseoflookupsordynamiclookups)orhaving
invalidproducttemplatesintheUXengine(thusmakingtheproductunusable).
1.5ConfiguratorPost-installscript
AfterInstallation orupgradeoftheConfigurator package,apost-install scriptwillberun.Thissection
describesthepostinstallactionsperformedbythescript.
1.5.1DeletionofConfiguratorAssetsdocuments
WitheachConfigurator upgrade,Documents (cscfgaObjectGraphSerialized) intheConfigurator Assets
folderwillbedeleted.
Sometimes theinstallation mightnotfinishsuccessfully, becausethetransaction generating theObject
Graphcachedocumentwillfail.
Itishighlyrecommended thatthedocumentis(re)generated byexecutingthefollowingsnippet:
String pcbaClassName = 'cscfga.ProductConfigurationBulkActions';
Callable pcbaCallable = (Callable) Type.forName(pcbaClassName).newInstance();
pcbaCallable.call('runObjectGraphDocGenerationQueueable', null);
1.5.2CSConfiguratorAsyncTaskCleanupSchedulable
Ajobwiththename‘CSConfigurator AsyncTaskCleanupSchedulable’ willbecreatedbythepost-install
script.ThisjobensuresthedeletionofallAsyncTasks whosenamescontain:
FINISHED-WITH_ERRORS intheirtitleandareolderthan48hours.
Bydefault,thejobisconfiguredtorunat3a.m.Orgtime.
Thedefaultjob‘CSConfigurator AsyncTaskCleanupSchedulable’ canbedeletedandreplacedwithacus-
tomjob,withthesamename,onwhichSystemAdminscanchangetherecurrencefrequency.
TheOrgAdministrator willreceiveanemailnotification incasethejobfailedindeletionorifthenumberof
attachments is5000ormore.
Thepost-install scriptwillnotdeleteorreplacethecustomjobwiththesamenameonthenextupgrade.
1.6ConfiguratoronCustomDomain(MyDomain)Orgs
Ingeneral,Configurator worksoncustomdomainorgs(MyDomainOrgs).
Therearehoweverseveralknownissues:
•Ifacustomdomaincontainsthe’-‘characterinitsname(URL),Configurator can’trunintheSalesforce
ServiceCloudConsole
•CustomcompilefortheUXengineonMyDomainOrgsmusthaveafulldomainURLincludedinthe
buttoncode,forexample:
/apex/cscfga__CompileAllDefinitionUIs?id={!cscfga__Product_Definition__c.Id}&template=
CustomTemplate_Name&overrideurl=https://test-test--c.eu6.visual.force.com/apex/
•Whileinpreviousversionsonlytheinstancewasrequired,forexample:
/apex/cscfga__CompileAllDefinitionUIs?id={!cscfga__Product_Definition__c.Id}&template=
CustomTemplate_Name&overrideurl=https://c.eu6.visual.force.com/apex/
Visualforce pagesinsideProductDefinitions(i.e.iFrames)maynotbedisplayedproperlyiftheSession
Settingsaren’talignedwithrecommended Salesforcedocumentation.
1.7Post-installactions
Thefollowingpost-install actionsarerequired:
•DeletetheObjectGraph cachedocumentfromthe“Configurator Assets”Documents folderandre-
compileallProductDefinitions
•Allcustompagesreferencing Configurator’s JavaScriptAPIandtheExecuteJavaScriptruleactions
shouldbecheckedforcorrectevaluation.
•OrgadminsshouldinstallthelatestversionsofthepackageswhichbuildonConfigurator’s JavaScript
API
2ThekeyfeaturesofConfigurator
2.1ProductCategories
ProductCategoriesallowproductstobeorganised. IfProductCategorieshavenotalreadybeensetup
withinConfigurator, thisisusuallythefirststepintheproductconfiguration process.ProductCategories
maybelinkedtogetherinhierarchies, withSub-Categories specifiedasbeingthechildofaparentProduct
Category.
2.1.1Creatinganewproductcategory
TocreateanewProductCategory:1.ClicktheProductCategorytabintheConfigurator application.
ForClassic:
ForLightning:
2.Enterthenameoftheproductcategoryinthefieldlabelled‘Name’.IftheProductCategoryisachild
ofanother,thentheparentmaybefoundbyclickingontheParentCategorylookupicon.Youmay
alsoprovideadescription ofthecategoryifrequired.
3.Finally,clickSave
Description ofthefields
Field Description
Name NameoftheProductCategory.
ParentCategory ParentCategoryofthecategorybeingcreated.
Description Description oftheProductCategory.
Sequence Determines thedisplaysequenceofproductcategoriesinthe
ProductConfiguration screen.
Field Description
Browseable ProductDefinitionswithinaProductCategorythatisnotbrowsable
willnotbeconfigurable asstandalone products.However,theycan
stillbeusedasrelatedproducts,whenlinkedthrougha‘Related
Product’attribute.Forexample,whenasetofproductsareonlysold
asabackuptoamainproducttheyshouldbeputinsideaProduct
CategorythatisActiveandnotBrowsable.
Active IfaProductCategoryisinactive,aSalesUserwillnotbeableto
configureanyoftheproductswithinthatcategory.Thismaybe
used,forexample,whenalltheproductswithinaProductCategory
arenotbeingsoldforanindefiniteperiodoftime.
DatesAvailable DatesAvailableisafeatureoftheProductConfigurator thatallowsa
UsertospecifyaparticulardaterangethataProductCategoryisto
beavailablefor.CertainProductsmayonlybesoldduringaspecific
windowoftime,ormaynotbeavailableafteracertaindate.Usethe
DateRangeobjecttocreatethedaterangetouseithere.
RestrictAccess The‘RestrictAccess’checkboxisusedinconjunction withthe
AccessPermissions buttonontheProductCategorydetailpage.
CheckingtheRestrictAccesscheckboxallowstheusertodeny
accesstoaProductCategorytoSalesforceuserswithcertain
profiles.
EligibilityRule Restrictsthesaleoftheproductsunderthiscategorybasedonthe
eligibilityrule.E.g.Aparticularproductcategorymayonlybesoldto
theIndustry‘Agriculture’.
ImportInformation IftheproductcategorywasimportedusingXMLorJSONthenthis
fieldwillbepre-populated withtheimportinformation.
Insummary,aProductCategorywillbeavailabletoanyEndUseronlyifit:
•isActive
•isBrowsable
•isconfiguredwithintheDateRangeorhasnoDateRangerestriction
•isnotrestrictedbytheUserProfile
•isnotrestrictedbytheEligibilityRule
2.1.2ProductCategorydetailspage
ThefollowingfeaturesandfunctionsareavailableforaProductCategory:
•Edit
•Delete
•Clone
•AccessPermissions
•ExporttoXML
•ExporttoJSON(onlyappearsifJSONexport/import packageisinstalledandbuttonisaddedtothe
pagelayout)
•SubCategories
•ProductDefinitions
•OfferCategoryAssociations
•Predicates
•ProfilePermissions
2.2ProductDefinitions
ProductDefinitionsdescribeproductsthatcanbeconfiguredforsaletothecustomer.
Theyareprimarilymadeupofasetofdataelementsreferredtoas‘AttributeDefinitions’.
ProductDefinitionscanbelinkedhierarchically, whereoneormoredefinitionsactasrelatedproductstoa
parent.
WhilecreatingaProductDefinition,tworecordtypeswillbeavailableasperbelow:
•RecordType–‘ProductDefinition’-shouldbeselectedwhilecreatingastandardProductDefinition
•RecordType-‘PackageDefinition’-shouldbeselectedwhendefiningaPackage
2.2.1Creatinganewproductdefinition
SelectionoftheProductDefinitionrecordtype:
ForClassic:
ForLightning:
Nextpage:ProductDefinitionEditpageafterselectingtheProductDefinitionRecordType:
ForClassic:
ForLightning:
FieldName Description
Name Nameoftheproductdefinition.
Label LabeloftheProductDefinitionthatisdisplayedontheProduct
Basketscreenasthenameoftheconfiguration. Ifleftblank,the
Namevalueisdisplayedinstead.
Description Description oftheProductDefinition.Thevalueofthisfieldisshown
intheselectionprocess,nexttotheProduct’sname.
IsSharedContextDefinition
(Deprecated)Propertynotinuse.
ProductCategory Productcategoryoftheproductdefinition.
Confignameisread-only Ifchecked,theproductdefinitionnamecannotbeeditedbyaSales
UserduringtheProductBasketcreationprocess(configuration
process).
Allowprogressfromincomplete
screensAnincompleteProductConfiguration canbesavedifthisoptionis
checked.TheUsercanmoveontonextscreenswithoutcompleting
thecurrentscreen,ifrequired,andrevisititlater.
Sequence Thesequencenumberdetermines thedisplayorderoftheProduct
Definitionswithinitsproductcategoryduringtheproduct
configuration process.
Active Aproductdefinitionisconfigurable onlyifitisactive.Thisappliesto
relatedproductstoo.
DatesAvailable SameasthatdescribedintheProductCategorysectionabove.
DefaultLineItemRecurrence
FrequencySetsthefrequencyforgeneratingbillsforaRecurringLineItem.The
optionsavailableareAnnual,Bi-Annual,Quarterly,Monthly,
FortnightlyandWeekly,Daily(currentlynotsupported). Displayed
undertheRecurringChargecolumnontheproductbasketdetail
page.
DefaultLineItemBilling
FrequencySetsthefrequencyforinvoicingthecustomer.Theoptionsavailable
areAnnual,Bi-Annual,Quarterly,Monthly,FortnightlyandWeekly,
Daily.DisplayedontheRecurringInvoiceAmountcolumnonthe
productbasketdetailpage.
RestrictAccess SameasthatdescribedintheProductCategorysectionabove.
IsArchived AnarchivedProductDefinitionisnotavailableforconfiguration. A
ProductDefinitioncanbesetasarchivedmanuallyorby
Configurator uponmeetingthearchivalcriteria.Duringtheimport
process,iftheProductDefinitionissettoarchived,thenewversion
replacestheoldversionoftheProductDefinition.
ImageURL TheProductDefinition’s imagecanbedisplayedbesideitsnameon
theProductConfiguration screenbyusingtheURLprovidedhere.
ReprocessRules(Deprecated) Propertynotinuse.
DefaultContractTermPeriod Definesthecontracttermperiod:Year,Month,WeekorDay.
ObjectMapping Thisfieldispopulatedwithalinktotheautomatically generatedmap
aftersavingaProductDefinition.Thiscanbeusedformappingthe
Opportunity’s (orAccount’s)fieldsthatarenecessaryforproduct
configuration. RefertotheObjectMappingssectionformoredetails.
EligibilityRule SameasthatdescribedintheProductCategorysectionabove.
ImportInformation SameasthatdescribedintheProductCategorysectionabove.
SharedContextDefinition
(Deprecated)Propertynotinuse.
RuntimeVersion AruntimeversioninwhichaProductDefinitionwillbeused.The
defaultvalueofthischeckboxissettov1.Thisneedstobesettov2
forthedefinitiontofunctioncorrectly.
FieldName Description
Reference Fieldauto-populated onSave.Thevalueofthisfieldisusedbythe
UXEngine.
Iteration RefertosectionContinuous versioningofProductDefinition.
AProductDefinitionnamemaynotbeunique,butiftherearetwoormoreunderthesameproductcategory/sub-
category,thentheyshouldhavedifferentnamestodistinguishthem.
Insummary,aProductDefinitionwillbeavailableforconfiguration toanyUseronlyifit:
•isActive
•isconfiguredwithintheDateRangeorhasnoDateRangerestrictions
•isnotrestrictedbytheUserProfile
•isnotrestrictedbytheEligibilityRule
•isnotArchived
NOTE:Theproductcategory’ssettingsoverridethoseoftheProductDefinition.Example:If
theProductDefinitionissetasActivebuttheProductCategoryisinactive,thentheProduct
Definitionwillnotbeavailableforconfiguration.
NOTE:Alldescendant ProductConfigurations (Children,Grandchildren …)willinherittheLine
ItemRecurrence Frequency, ContractTermandContractTermPeriodfromtheroot(Parent)
ProductConfiguration. KeepthisinmindasitisreflectedontheBasketDetailPage(alldescen-
dantProductConfigurations usetherootLineItemRecurrence Frequency,ContractTermand
ContractTermPeriodvaluesforcalculation) intheformoftheamounts(TotalPriceandTotal
ContractValue)beingcharged.
TheReferencefieldonProductDefinitionisauto-populated onsave.Thevalueofthisfieldisaconcate-
nationoftheProductCategorynamewiththeProductDefinitionnamewherespacesarereplacedwith
underscores (_).Ifitisnotpopulatedproperly(i.e.insteadofCategory_name:Definition_name itispopu-
latedwithnull:Definition_name ),amanualintervention isneeded:editandsavetheProductCategory
andrecompiletheProductDefinition.
2.2.2CompilationofProductDefinitions
Inorderforadefinition,withtheruntimesettov2,tobeusedintheconfiguration process,itneedstobe
compiled.Thiscanbedoneinanumberofways.
Theresultsofthedefaultcompilation arethefollowingattachments:
•ProductModelData
•ProductRulesData
•StandardOnlineTemplate
ProductModelDataattachment storestheinformation aboutthemodelbeingcreated,suchaswhichfields
shouldexistandbepopulatedwhencreatingaProductConfiguration outofthecurrentProductDefinition.
ProductRulesDataattachment storestheinformation abouttherulesthataffecttheProductDefinition.
StandardOnlineTemplateattachment definesthelayoutofthepageonwhichaProductConfiguration is
beingconfigured.
ForeachScreenFlowtheDefinitionhas,twoStandardOnlineTemplatesaregenerated-oneforClassic
andoneforLightningversion.
WhenachangeismadeintheProductDefinition’s meta-model hierarchy,thatis,intherecordsrelatedto
theProductDefinition,itisnecessaryto(re)compile themodelandtheUItemplateforthechangestotake
effect.
WhenoneoftheSalesforceobjectsintheProductDefinition’s meta-model hierarchyisaugmented (cus-
tomised)withanadditionalfield,itisnecessarytodeletethedocument cscfgaObjectGraphSerialized
inthedocumentfolderConfigurator Assets,sothatthenewdocumentcanbegenerated.Also,allproduct
definitionsmustberecompiled.
CompilingaProductDefinition
Thisisdonefromtheproductdefinitionpage.Bydefault,the“CompileOnlineRules&UI”buttonisadded
totheproductdefinitionpagelayouttodothis,anditcanbeaccessedfromSalesforceClassicUI.
TheCompilebuttonhasbeenrepurposed asaQuickActiononLightningExperience, allowingusersto
successfully compileProductDefinitiononLightningExperience. Itneedstobeaddedtothepagelayout
fortheProductDefinitionobject,andit’sfoundintheMobile&Lightningactions.
Ifforsomereasonthecompilation ofaProductDefinitionfails,theUIwillcontaintheexceptionmessage
fromthecompilation process.Themessagewillbedescriptiveenoughtogivegooddirectiontoidentify
theissueintheproductmodel.
CompilingmultipleProductDefinitions
Compilingmultipleproductdefinitions,justascompilingasingleproductdefinition,includescapturingthe
model,rulesandtemplatesforeachscreenflow.
Uponcompilation start,theuserisredirectedtoanewpagewithaprogressbardisplayingthecurrentstate
ofprocessingandthecompilation resultmessagelist.
Resultmessagescanindicatesuccess,warningorerrorforeachstageofProductDefinitioncompilation
(model,rules,screenflowtemplates)andforeachselectedProductDefinition.
InordertocompileProductDefinitionswithacustomtemplate,anewlistbuttonshouldbecreatedpro-
viding“template”and”templateName” parameters inabuttonURL.Thesameapproachisusedwhen
compilingasingleProductDefinitionwithacustomtemplate.
Thereisalimitonthemaximumnumberofproductdefinitionsthatcanbecompiledinbulk.Thelimitis
relatedtothenumberofdefinedscreenflowsoftheselectedproductdefinitions.Inthesimplestcasewhere
productdefinitionscontainonlythedefaultscreenflow,themaximumnumberofproductdefinitionstobe
compiledis50.Ifthelimitisreached,awarningmessagewillbedisplayed.
CompilemultipleProductDefinitions islimitedtotheSalesforceClassicUIonly.
2.2.3ContinuousversioningofProductDefinitions
Configurator nowtrackschangestoProductDefinitionrecordsandallrecordsassociatedwithit,andup-
datestheversioninformation ontheProductDefinitionforstructural,behavioural andlayoutchanges.
Thefieldcscfga__iteration__c containsinformation onthecurrentversionsofthethreeareasthechanges
totherelatedsObjectscanimpact:
•structural-attributedefinitionsorattributefielddefinitionswereaddedto,modified,ordeletedfrom
theproductdefinition
•behavioural -behaviour-related sObjectrecords(rules,predicates, actions,selectoptions,object
mappings,lookupqueries,lookupconfigs,availableselectoptions,availableproductoptions)were
eitheradded,modifiedordeleted
•layout-Screenflows and/orrelatedsObjects(configuration screens,screensections,buttons)were
eitheradded,modified,deleted,orassignedtotheProductDefinition
Thefieldcontainsthecurrentiterationforeachimpactareaseparatedbyacolonintheformat
structural:behavioral:layout, e.g.‘4:5:1’.
Thefieldcscfga__product_definition_iteration__c containstheinformation onthelastversionofthe
ProductDefinitiontheconfiguration inquestioniscompatible with.
Wheneditingaconfiguration, theUXEnginewillcomparetheversionofthecurrentlyavailablecompiled
modelwiththeversionofthemodeltheconfiguration waslastsavedwith,andifstructuralnumbersdiffer
uponsave,theIntegratedProductConfiguration upgraderwillberun.Formoreinfoonthisrefertothe
IntegrationofProductConfiguration Upgradersection.
2.3AttributeDefinitions
AnAttributeDefinitionisafieldassociatedwithaspecificProductDefinition.Attributesmaybedefined
toappearontheconfiguration screenortoappearaslineitemsandmayhavepricesandrulesassociated
withthem.
Whenlineitemattributesrecurrencyneedstobechanged,thebestpracticeistocreateanewattribute
ratherthanedittheexistingone.
2.3.1CreateanewAttributeDefinition
TocreateanewAttributeDefinition:
1.SelecttherelevantproductfromtheProductDefinitionstab.
2.ScrolldowntotheAttributeDefinitionsrelatedlistandselectNewAttributeDefinition.Thescreen
thatisgeneratedisshownbelow:
3.EnterthenameoftheattributeinthefieldlabelledName.Iftextisenteredinthedescription field
Label,thiswillbeshownduringtheConfiguration process,insteadofthenameoftheattributedefi-
nition.
NOTE:Forcorrectreferencing ofattributenames,pleaseensurethattheAttributeDefinition
namesareuniqueacrossProductandParent-Child/Children Producthierarchies.
2.3.2Descriptionofthefields
FieldName Description
ProductDefinition NameoftheProductDefinitiontowhichtheAttributeDefinition
belongs.
Name NameoftheAttributeDefinition.
Label Valueenteredinthisfieldwillbedisplayedduringproduct
configuration insteadoftheAttributeDefinitionname.
Type AttributeDefinitiontype(seetableAttributeDefinitionDataType
section).
DataType Selectthedatatypefortheattributehere.Iftheattributedefinitionis
usedasafilterinalookup,thentheattribute’sdatatypemustmatch
thetypeofthefieldusedforfiltering(lookupquery)inthelookup
table.
DefaultValue Defaultvaluefortheattribute.Thevalueorexpressionenteredin
thisvaluewillbeshownaccordingly duringordercapturetime.Ifthe
defaultvaluematchesoneoftheoptionsonaselectlistorradio
buttonlist,thenthisvaluewillbepre-selected. Thedefaultvaluebox
alsodoublesasthespacetoentertheformulaforacalculation.
Required MakestheAttributeDefinitionamandatoryfieldduring
configuration.
Hidden Hidestheattributeduringtheconfiguration process.Thiscanbe
usedforperforming background taskssuchascalculatingprices
duringtheconfiguration.
EnableNullOption ANullValuemayalsobecreatedforanAttributedefinitionby
checkingthebox.Thisgivesanoptionof‘-None-’forfieldsthat
providealistofchoices(attributetypesSelectListandRadiobutton).
Forallotherattributedefinitiontypes,whenticked–itwon’tmake
anydifferenceregardingattributevalues,exceptforoneattribute
definitiontype:Lookup.IfanAttributedefinitionisusedforlookup,
andifthereturnvalueshouldbeoftypenumber(Decimal,Boolean,
Double,orInteger),thentheEnablenulloptionshouldnotbeticked.
EnableMultipleSelection Ifchecked,thisenablesmultipleselectionsforanAttributeDefinition
oftype‘Lookup’.Duringtheordercapturetime,agivenattribute
definitionwillnotactasaclassiclookupfield,butasarelated
product.TheUserwillseeanadditionalrelatedlistattheendofthe
screeninsteadoftheclassiclookupattribute.
SelectListLookup Thisisanon/offtogglebetweenthepop-upwindowlookupand
selectlistlookup.
MinimumInputLength Thisisthenumberofcharactersthatneedtobeenteredintheinput
boxbeforeanyrequestissenttotheserverfortheSelectList
Lookup.Whennovalueisset,thelookupwillaskfor3charactersby
default.
FieldName Description
ColumnSizeCSV Acomma-separated listofcolumnwidthsusedinaselectlist
lookup.Whenmorefieldsaremappedinobjectmappingforlookup
config,theymayvaryinsize.TofittheUIdisplaytomorerealistic
widths(thanequalwidthssplit)thislistmaybeusedtodefineeach
columnwidthofselectlistitems.TheCSSunitusedforwidthisem.
(example: style=”width: 10em;” ).ThefirstnumberintheCSVlist
mapstothefirstfield,thesecondnumbertothesecondfield…etc..
Thisfieldcanbeusedtodefinewhichfieldwillbeusedasthe
displayvalueoncetherecordisselected.
EnablePredictiveSearch ForattributetypeSelectList,thisenablesanautomaticsearchwhile
theUseristyping.
CustomValidationPattern ThevalueenteredinthisfieldwillbeusedasaRegularexpression
patternandwillvalidatethevalueoftheAttributeatordercapture
time(intheconfiguration process).UseforUserInputandDate
attributetypesonly.Evaluationofthecustomvalidationpatternsis
runwhentheAttributefieldlosesfocus,givingtheUserimmediate
feedback.Customvalidationisalwaysrunaftervalidationofthedata
typeformat.
CustomValidationErrorMessage Errormessagetextforthisattributedefinitionincaseofanerror.
UseforUserInputandDateattributetypesonly.
Min(Deprecated) Propertynotinuse.
Max Themaximumcardinalityforthisattribute.UseforMulti-Select
LookupsandRelatedProducttypeattributesonly
Scale IftheattributetypeisDecimal,thenusethisfieldtodenotethe
maximumnumberofdecimalplacesallowed.Ifnovalueisprovided
here,thedefaultvalueof2decimalplaceswillbestored.
Calculation Sequence Represents thesequencefortheorderofexecutionofcalculation
typeattributedefinitions. Thesmallersequenceattributeswillbe
executedfirst.Note:WhenaCalculation attributecontainsan
expression(incurlybraces)andithasaCalculation Sequence,this
shouldbeuniquetoensureanappropriate calculationsequenceand
validdata.
DisableQuantity Ifchecked,theQuantityfieldwillnotbedisplayedforchildproducts.
OnlyrelevantfortypeRelatedProductonedit.Note:Needstobe
addedtotheAttributedefinitionlayout.
OutputMapping MapsavaluefromAttributetoacustomfieldonOrder(oranyother
object).
CascadeValue(Deprecated) Propertynotinuse.
LookupConfig Usedtocreatearelationship betweentheLookuptypeattribute
definitionandaLookupConfig.
LookupQuery Usedtocreatearelationship betweentheLookuptypeattribute
definitionandaLookupQuery.
InLineItem Ifchecked,thisattributedefinitionisdisplayedasalineitemonthe
configuredproductdetails.
Recurring Ifalineitemshouldbechargedregularly(forexample,
subscriptions), thenthischeckboxshouldbechecked.Notethatthe
Recurrence frequencyforallattributetypesoftheproductdefinition
isdetermined bythevalueintheDefaultLineItemRecurrence
FrequencyfieldontheProductDefinition.
FieldName Description
LineItemDescription ThevalueenteredinthisfieldwillbedisplayedastheLineItem
nameontheconfiguredproductintheproductbasket;else‘EMPTY’
willbedisplayedfornon‘TextDisplay’typeattributedefinitions.
Mathematical operatorscanbeusedinlineitemdescriptions by
escapingthemwithabackslash\e.g.‘ContractTerm\-Annual’
wouldbedisplayedas‘ContractTerm–Annual’.Operatorssuchas
‘=’,‘+’,‘-’,‘’and’/’needthebackslash,asdo’{}’,’()’,andanyother
specialcharacters. Concatenation ofconstantvalueswithdynamic
ones(i.e.valueofacertainattributewithafixedvalue)should
alwaysbedonewiththeadditionofsingleordoublequotes.Here
aresomeexamplesofconcatenation: {MonthlyCharge}{Contract
Duration}&““&“perYear”{MonthlyCharge}*{ContractDuration}&
‘‘&‘perYear’‘TotalAmountis’+’’+{MonthlyCharge}*{Contract}
LineItemSequence Determines theorderofdisplayoflineitemsamongconfigured
productsonthebasketdetailpage.LineItemswithasmaller
sequencenumberwillbedisplayedatthetopofthelist.
BasePrice ThevalueenteredintheBasepricefieldwillbeusedasthepricefor
thisattributeifapriceisnototherwisecalculated(forexample:by
usingtheSetPriceAction).Thispricewillbeautomatically addedto
theconfiguration oncecomplete.Thepricegiventoanattributeofa
configuration maybesetinseveralways.TheBasePricefieldonthe
AttributeDefinitiondetailpageisaCurrency(16,2)typeoffield,
whichmeansvaluesenteredinitmustcorrespond totheuser’s
locale.TheBasePriceshouldbedefinedasBasePricewhenusedto
setthevaluethroughJavaScript.Thispricewillbedisplayedinthe
Salespricecolumnonthebasketpage.
IsRateLineItem RateLineItemsarelistedasstandardlineitemsonthebasketdetail
page,buttheirpricewillnotbetotaledinanyofthesums.TheRate
LineItemcanhaveaprice,andthatpricecanbeusedlateroninthe
billingprocessforthecalculationofactualchargesforspecificusage.
Therate/usagecanhaveareferenceamount,i.e.per100kb.Rate
lineitemscanberecurringornon-recurring.
ReferenceValue(Deprecated) Propertynotinuse.
Desynchronises Bundle
(Deprecated)Propertynotinuse.
Configuration OutputMapping MapsavaluefromtheAttributetoacustomfieldontheProduct
Configuration record.FieldsfromtheConfigurator package(ones
withacscfgaprefix)onProductConfiguration aretobeusedby
Configurator itselfandthereforeshouldneverbeusedasthetarget
forConfiguration OutputMapping.
Enableforhighvolumes
(Deprecated)Propertynotinuse.
ShowinSummary(Deprecated) Propertynotinuse.
AttributeHelpText Anytext/valueenteredinthisfieldwillbeshownastheattribute’s
HelptextontheConfiguration Screen.TheHelpTextappliestothe
followingattributetypes:Calculation, Checkbox,Lookup,SelectList,
UserInput,RadioButton,Date,andDisplayValue.AttributeHelp
textdoesnotsupportHTMLorattributereferences. Itcannotbe
appliedtothefollowingattributetypes:TextDisplay,Related
Product,andMultipleLookupAttribute(LookupAttributeTypewith
EnabledMultipleSelectionoption).
FieldName Description
StoreasJSON Ifticked,theAttributewillbestoredinaJSONfileontheProduct
Configuration. PleaserefertothesectionAttributesasJSONfor
moreinfo.
2.3.3CustomValidationConsideration
AllfieldsrelatedtoCustomValidationmustbepopulated.OtherwisethecompilingofProductDefinitions
mayfail.Forthispurpose,allcustomvalidationpatternswillbecheckedintheUXengineforexisting
AttributeDefinitionstoensuretheyhavetherelatedfieldvaluesset.
Asitmightcauseunexpected behaviour,youcancheckifthereareanysuchcasesontheorgwiththe
followingquery:
select id, cscfga__Pattern__c, cscfga__Custom_Validation_Error_Message__c
fromcscfga__Attribute_Definition__c
where(
cscfga__Pattern__c != null
orcscfga__Custom_Validation_Error_Message__c != null
) andcscfga__Product_Definition__r.cscfga__runtime_version__c ='v2'
2.3.4ReferencingtheAttributeDefinition
Configurator allowstheusertousethevalueofanattributeincalculations andexpressions elsewherein
theconfiguration. ThisopensupmanyoptionstotheUserintermsofsettingAttributeprices,Configuration
names,LineItemdescriptions, andAttributevalues.Theusercanalsoeasilyreferenceadatavaluefroma
parentorchildconfiguration. Thisisespeciallyusefulwhenpricingmayvarydependingontheconfiguration
ofaRelatedProduct.
Referencing theattributevalueinformulas
AnAttributecanreferencetheValueofanotherAttributefromthesameProductDefinitionbyenclosing
theAttributeNameincurlybraces,withtheValueabletobeusedinexpressions andcalculations.
AnexampleofanAttributeValuebeingusedinapricecalculationisshownbelow.HereLineOption,
Router,andSpeedaretheproductdefinitionsthathaveaPriceattributedefinition.
Classicversion:
Lightningversion:
NOTE:WheneveravalueusedinanActionisanexpression(anythingenclosedincurlybraces),
the‘Valueisexpression’ checkboxmustbeticked.
Referencing theattribute’sfieldvaluesduringconfiguration
NOTE:DifferencebetweenanAttributeDefinitionandanAttribute:AttributeDefinitionsspecify
themetadataforAttributes-theabstractmodel.Atruntime,whenaninstanceofaproduct
isselectedtobeconfigured, asetofAttributesiscreatedfromtheAttributeDefinitionsand
theseholdthevaluessetforthisparticularcase.TheAttributesformtheconcreteProduct
Configuration.
Duringtheconfiguration process,eachattribute(notAttributedefinition),canobtaincertainpropertyvalues.
Forexample,atthebeginningoftheconfiguration process,oneattributeisnotsetasalineitembydefault
(suchasExtraminutesinoneparticularmobileTariff).Duringtheconfiguration process,astheSalesperson
configures,andwhencertainconditionsaremet(forexample,theSalesperson selectsadifferentTariff,one
thatdoesnotincludeextraminutespreviouslyselected),theExtraminutesattributebecomeschargeable:
alineitem.
PropertiesofanAttributecanbereferencedusingtheAttributenamefollowedbyaperiod‘.’andthenthe
nameofthefield.Forexample,{NameofAttribute.name _of_the_field}.Alistoffieldsthatcanbereferenced
isgiveninthetablebelow.
Property Values Meaning
name name ReturnstheAttributename.
baseprice [Decimal] ReturnstheAttributebaseprice.
price [Decimal] ThecurrentpriceassociatedwiththisAttribute
(theattributedoesnothavetobealineitemfor
thepricetocountinthetotalsforthe
configuration).
active true/false ReturnstrueiftheAttributeisactive,falseif
disabled.
islineitem true/false ReturnstrueiftheAttributeisalineitem,falseif
not.
defislineitem true/false ReturnstrueiftheAttributeisalineitemby
default,falseifnot.
lineitemsequence [Integer] ReturnsthesequencevalueoftheAttributefor
lineitemsorting.
isrecurring true/false ReturnstrueiftheAttributeisaRecurringLine
Item,falseifnot.
isrequired true/false ReturnstrueiftheAttributeiscurrently
required/mandatory, falseifnot.
CheckingthepropertyofanAttributeatordercapturetimecanbeusefulwhen,forexample,theUserdoes
nothavetherighttoaccesstheattributedefinitionitselftocheckitssetup,butneedstoseetheproperty
ofthefirstattribute.
Example:Calculation onProductdefinitionandextractsecondattributevalueforfieldslistedaboveusing
curlybrackets{}.
Attribute(LineSpeedReq)willcalculateifanotherAttribute(LineSpeed)isrequired:
ResultofLineSpeedReqatordercapturetime:
LineSpeedAttributeismandatory(denotedwithaverticalredline).LineSpeedReqhas‘calculated’ the
sameinformation usingtheexpression: {LineSpeed.isrequired}.
Referencing fromobjects
CertainpropertiesofanOpportunity influencethewayaproductcanbeconfigured. Forexample,forone
typeofOpportunity, aproductcanobtainonlyonesetofvalues,whileforanothertypeofOpportunity, a
productcanobtainallpossiblesetsofvalues.
UsingObjectMapping,aUsercantakeavaluefromafieldontheOpportunity associatedwiththeProduct
Configuration andreferenceafieldfromanyobjectassociatedwithanOpportunity. Toreferenceafieldon
theOpportunity, forexample,thesyntax{$Opportunity:Industry} willreferencethe‘Industry’standard
fieldontheAccountoftheOpportunity whenafieldmappinghasbeendefined.
Pleasenotethattobeabletoreferenceavalueontheopportunity, afieldmappingmustbedefined,map-
pingthefieldontheOpportunity. Inthecaseofanopportunity, thereferenceafterthecoloninthesyntax
isthevalueenteredintothe‘ToField’ontheFieldMapping.
Ifyou’reusingchildconfigurations and$Parenttoreferencethevaluefromtheparentconfiguration tothe
child,and$Opportunity toreferencethevaluefromOpportunity toeitherconfiguration –makesureboth
Objectmappings(oneonthechildandoneontheparentconfiguration) havethesamefieldsmapped.
IftheobjectthatyouwouldliketoreferenceislinkedtoanOpportunity viaacustomfield,thestandard
Salesforcecustomrelationship suffixshouldbeappendedtotheendofthecustomfieldnameinthe‘From
Type’field.Thissuffixis’__r’.
BesidesObjectmapping,itisalsopossibletomapotherobjectssuchasaProductBasketoranAccount.
Pleaserefertothesection$References formoreinformation onallavailable$references.
FormoreinfoonObjectMappings,pleaserefertotheObjectMappingsection.
Configuration OutputMapping
Toaidreportingonconfiguration data,itispossibletoconfigureanyattributetohaveitsvaluemapped
toafieldontheProductConfiguration record.ThisisspecifiedusingtheConfiguration OutputMapping
fieldonAttributeDefinitionbyindicatingtheAPInameofthefield(i.e.withthesuffix__c)ontheProduct_-
Configuration __cobject.
TheProductConfiguration fieldshouldbeofacompatible datatype,otherwiseanerrorwilloccurwhen
savingtheAttributeDefinition.
Thefollowingattributedatatypestoobjectfieldtypemappingsaresupported:
•String–Email,Phone,Picklist,Multi-select Picklist,Text,TextArea,TextAreaLong,TextAreaRich,
TextEncrypted
•Checkbox/Boolean –Checkbox
•Integer/Decimal/Double –Currency,Number,Percent,Geolocation
•Lookup/String –Lookup
•Date–Date,DateTime
StringDataTypefieldscanbealteredinawaythatSalesforcemayformatthedata(suchasnumberLocale
orCurrencyformatting, adding‘http://’atthebeginningofanURL,adding‘%’tothePercentfield,and
soon).ThelookupvalueisstoredasanIdbutdisplayedasaName,andthetimewillalwaysbesetto
00:00:00GMTwhenmappingtoaDateTimefield.
AsperSalesforcerestrictions, nodirectmappingtoaGeolocation fieldispossible,instead,attributesmust
bemappedtothecomponent fieldsGeolocation LongitudeandLatitude:thesuffixforthesefieldsis__-
Longitude__sand__Latitude__sinsteadof__c,andtheyarecase-sensitive.
MappingtoFormula,AutoNumber,andRoll-UpSummaryfieldsisnotsupported.
NOTE:MakesuremappingisdonetoafieldwithauniquenameontheProductConfiguration.
i.e.ifacustomfieldnamedQuantityhasbeencreatedoncscfga__Product_Configuration __c,
thesystemwon’tbeabletoidentifyonwhichfieldtomapasitwillfindtwoQuantityfields:one
manuallycreatedandonefromtheConfigurator package(cscfga__Quantity__c).
AgoodpracticeistomakesurethattheAttributeissettorequiredwhenafieldonaProductConfiguration
isalsosetasrequired.IfafieldonaProductConfiguration issetasunique,itfallsontheProductDesigner
tomakesuretheAttributefieldvalueisalsounique.Mappingtothesamefieldfrommultipledifferent
attributesisnotsupported(arandomattributevaluewillbestored).
NOTE:IfthefieldonaProductConfiguration hasbeenchanged(i.e.DataType)ordeletedaf-
tertheconfiguration outputmappinghasbeendefined,themappingwillbecomeinvalid.Care
shouldbetakentoavoidthis,asitwillgenerateanerrorwhenpersistingaProductConfig-
uration.Additionally, pleasenotethatmappingintoConfigurator fields(oneswiththecscfga
prefix)shouldbeavoided.ThosefieldsareusedbytheConfigurator itselfandshouldneverbe
usedasthetargetforConfiguration OutputMapping.
ParentConfigurations
CloudSense Configurator allowsthecreationofaparent-child relationship betweenproducts.Hereisan
exampleofaparent-child relationbetweenproducts:
•Amobileoperatorcanofferamobilephonepackagethatincludesaspecifictariffplan.Ifatariffplan
ispurchasedaspartofthepackage,thenitisregardedasarelatedproduct(childproduct)ofthe
parent/root product(Mobilephone).
RelatedProductscanreferenceanyattributeontheparentusingthesyntax:
{$Parent:Name of Attribute}
Formoreinfo,pleaseconsultthe$Parentsection.
Childconfigurations
Theinformation collectedonaRelatedProductmayalsobeneededtodeterminechoicesavailableonthe
parentconfiguration. ThisfeaturecouldbeusefulwhenaRelatedProductfunctionsasaconstituent part
oftheParentConfiguration, andnotasastandalone productinitsownright.Itmayalsobeusefulifthe
choicesmadeonaRelatedProductaffectthepriceoftheParentconfiguration.
ThereferencestartswiththenameoftheRelatedProductAttribute,anoptionalindexoftherelatedproduct
thattheUserwishestoquery,andthenthenameoftheAttributethatyouwishtoreference.
AnexampleofaCalculationthatreferencesthe‘NumberofUsers’AttributeonthesecondRelatedProduct
isgivenbelowandusestheform:
{Related Product Attribute Name|1:Number of Users}
NOTE:Indexingstartsat0forthefirstRelatedProductandthenincrements by1foreach
subsequent RelatedProduct.
UponaddinganewrelatedproducttotheparentProductConfiguration, eachRelatedProductnameis
createdbyaddinganindexnumbertothenameofthatRelatedProduct.
IncasetheRelatedProductwasdeleted,eitheratthebeginning,end,orinthemiddleoftheRelatedProduct
list,thenextaddedRelatedProductnamewouldhavethenameandthenextwholenumberbasedonthe
lastRelatedProductinthelist.
IfallRelatedProductsaredeleted,thefirstnewRelatedProductwillhavetheRelatedProductnamewith
thenumberone(1)appendedtoit,butitsindexwillbe0.
IfaRelatedProductnameisrenamedmanually,thenextRelatedProductnamewillbecreatedfromthe
nameoftheRelatedProductandthatRelatedProduct’sindex.ThisistheonlysituationinwhichaUser
canhaveseveralRelatedProductnamesthathavethesamename.IfaUserchangestheRelatedProduct
namemanually,wedonotguaranteethecorrectness ofnamingrelatedproducts.
2.4Attributedefinitiontypesexplained
ThenextstepistochoosetheTypeofattribute.Thecharacteristics oftheattributeanditsappearance on
thescreenaredetermined bythetypeofattributeyouchoose.
SeveraldatatypesareavailableinConfigurator forAttributedefinition.WhencreatingAttributeDefinitions,
makesurethedatatypeiscompatiblewiththedatatypetobeusedintheAttributedefinitiontype(example:
theattributedefinitionoftypeDateshouldhaveitsdatatypesettoDate).
2.4.1Attributedefinitiontype-Calculation
Attributesoftypecalculationcanbeusedtoreferencedatafromotherattributetypesintheformofan
expression. Thisisdonebyenclosingtheattributewithacurlybracketinthedefaultvalue.ACalculation
AttributewithanexpressioninitsDefaultValuemusthaveauniqueCalculationSequence.Thiswillensure
properexecutionofcalculations, anddataintegrity.
TheCalculation DataTypecanbeanyof:String,Decimal,Double,Integer,BooleanoraDate.
Configurator isabletoperformcalculations baseduponnumericalvaluesenteredintootherfields.This
may,forexample,beapricecalculationtobeshownonscreentotheConfigurator User,orthequantityof
acomponent neededforacertainspecification ofaproduct.
FormulasareenteredintotheDefaultValuefield,andtherearefourmathematical operatorsthatmaybe
used.
•Addition:denotedby‘+’
•Subtraction, denotedby‘-’
•Multiplication, denotedby’*’
•Division,denotedby‘/’
Pleasebeawarethatthenormalorderingofoperatorsdoesnotapply.Thismeansthatacalculationof
‘10+58’wouldequal120ifenteredintheformatshownabove,ratherthan50.Bracketsmustbeusedto
determinetheorderinwhichthecalculations areperformed. Theaboveformulawouldneedtobedisplayed
as’10+(58)’forthecorrectoutputtobedisplayed.
Calculation Attributedefinitiontypesareoftenusedincombination withotherattributetypes.Wecanuse
theLookupattributetofetchtheIdofonerecord,andwiththeCalculation Attribute,wecaneasilyfetch
thevalueofadifferentfieldofthatsamerecord.
TheCalculation AttributetypecanbeusedtodisplaydatatakenfromanObject,suchasatableofad-
dresses.Inthiscasetheremustalreadybealookupattribute,andObjectandFieldmappingsdefined.The
nameofthelookupattributeandtheAPInameofthefieldintheObjectmustbeknown(eachcolumngets
the__csuffixinSalesforce).
Whenusingdynamiclookups,itisgoodpracticetowritetheAPInameoftheFieldbeingcalled(after
semicolon)inlowercaseletterseveniftherealAPInameiswritteninacombination ofupperandlower
letters:
{$Lookup(LookupQueryName):object_field__c}
ALookupAttributemustalreadybeinplaceinordertocreateacalculationbasedonanObject.Toseehow
tocreateaLookupAttributedefinition,refertotheLookupsectioninchaptersLookupConfigsandLookup
Queries.
TheoutputoftheexpressiondefinesitsDataType.Forexample,ifacalculationsumsuptwootherat-
tributesoftypeDecimal,thecalculationattributecanbeaDecimaloranInteger.Ifthecalculationattribute
referencesanId,thenitsDataTypeshouldbeString.
Whendesigning,itisimportanttoknowthedatatypeofavaluethataCalculationshoulddisplayandstore.
Considerations andLimitations
•Thisvaluecanalsobeastringvalue,however,isnotgoodutilizationoftheCalculation attribute.A
farbettersolutionforsolidstringvaluesisaDisplayValueattributetype.
•ItsDefaultValuemustnotbeleftemptyorcontainaliteralvalue.Thisensuresproperfunctioning of
theCalculation AttributeDefinitionType.
•UsingSetValueactiononaCalculation Attributeisnotgoodpractice.TheCalculation Attributeas
suchexpectsanexpressioninitsdefaultvalueandthatisitssolepurpose–tocalculatetheexpression.
IfanAttribute’svalueshouldbesetwithaSetValueaction(i.e.becauseofbusinessrules),butthe
AttributeneedstohaveaLabelandnon-editable value,thentheAttributetypeshouldbeDisplay
Value.
AdviceonModellingBestPractice
Calculation AttributesshouldnotrelyonthevalueofotherAttributesifthoseotherAttributescanbedis-
abled.
Ratherthanimplementthis:
•AttributeX(Type=UserInput):
•AttributeY(Type=Calculation): Calculation referencesAttributeX
•RuleAthatcausesAttributeXtobedisabled.
TheProductModellershouldimplementthis:
•AttributeX(Type=UserInput):
•AttributeY(Type=UserInput):
•RuleAthatcausesAttributeXtobedisabled.
•RuleBthatcausesthevalueofAttributeYtobecalculatedandset
•RuleBissequencedsuchthatitexecutesAFTERRuleA.
Tosummarize: ifyouuseaCalculationAttributethatisreferencing disabledAttributesintheproductmodel,
pleasereplacethecalculation(defaultvalueexpression) withacalculationexpressionintheruleaction.
2.4.2Attributedefinitiontype-Checkbox
Usingthisattributecreatesacheckboxelementontheconfiguration. Acheckboxgivesa‘Yes’or‘No’value
totheattributedependingonwhethertheuserclickstheboxornot.Thedefaultvaluecanalsobesetto
indicatethecheckboxstatewhencreatingconfigurations.
Theusercanalsousethecheckboxinarulebyspecifyingeither‘Yes’or‘No’inthePredicateorActionof
therule.WhencreatingaPredicatethatwillevaluatewhetheracheckboxistickedornot,values‘Yes’and
‘No’shouldbeusedforevaluation.Otherwise,theevaluationmightnotworkproperly.
AsopposedtotheSalesforcecheckboxfieldtype,theConfigurator’s checkboxattributecanhave‘Yes’
(ticked)and‘No’(un-ticked)values.
ThedatatypeforthisattributetypeshouldbeBoolean.
2.4.3Attributedefinitiontype-Date
UsingthiscreatesaDateelementontheconfiguration. Auseristhenabletoclickonthedateboxtotoggle
adatepickerelementtoselectadateorclickonthebuttontoselecttoday’sdate.Theuserisalsoableto
enteradatemanuallyinthedateboxineithertheISOformat(yyyy-mm-dd) orusingthedateseparators
intheuserscurrentselectedlocale.
TheDate’sdatatypeshouldalwaysbeDate.
Tosupportlegacyproducts,StringisalsosupportedasadatatypeforDateattributes.AttributeswithDate
valueandDataTypeStringwillnotbeabletouseanyofthenewfunctionality aroundtheDatedatatype.
Thedefaultvalueforanydateattributeissettocurrent/systemdate(ifnotsetotherwiseusingtheDefault
Valueoption)andtoday’sdateisshownontherightofthebox.
Whentypingadatevalueintothedatefield,inputvalidationisnotrestricted.Dateparsingistoleranttorea-
sonablevariationsofdateformatwithinthelocaleconstraint.Forexample,theusercantypedd/mm/yyyy
ordd-mm-yyyy formatandstillhaveitunderstood. Separatorscanbedot‘.’,slash‘/’,dash‘-’,pipe‘|’,and
space’’.Thisdependsontheuser’scurrentlocale.
2.4.4DateDatatypeconsiderations
DateandUserInputattributetypesexpectthedatetobeenteredinthecurrentuser’slocale,andpresent
itinthesameway.
DisplayValue,Calculation andTextDisplayattributetypescanonlydisplaythereferencedorcalculated
date,andtheydosointhecurrentUser’slocale.
Besidesfixedanddynamically assignedDatevaluetoaCalculation attribute,onecanalsousethe‘Today’
referenceviz.{$Today}whichreturnsthecurrentdatevalue.
NOTE:Ifyou’resettingavalueofanattributewith{$Today}intheSetvalueaction–please
makesureyourattributeisof‘DisplayValue’TypewithDataType‘Date’.Thiswillstoreyour
attribute’sdateintheISOformatandevaluationwithotherDateattributeswillbepossible.
Usingafixed,predefineddateinacalculationexpressionintheformofadateliteral(i.e.directlyentering
thedateintheCalculation’s defaultvaluefield)isnotsupportedwiththeDatedatatype.Thisisonlya
limitationwhenthereisarequirement tospecifyafixeddateatdesigntime—ingeneralthisisanunusual
caseasdateswillgenerallybeuser-selected orderivedfromreferencedataatruntime.
Aworkaround forthislimitationistodefineaDisplayValueattributewiththedatatypeDate,putthe
requireddateasitsDefaultvalueintheISO8601format(yyyy-mm-dd), andreferencethatattributeinthe
calculation.
Referencing TextDisplayattributescontainingdatesisnotsupportedinCalculationattributes.UseDisplay
ValueattributeswithaDatedatatype.
RegardingSelectListsandRadioButtons,theProductDesignerhastotakecarewhendefiningtheselect
optionsthatareusedinsuchattributes.WhencreatingtheselectoptionsforattributeswiththeDatedata
type,theoptionlabelisn’tconstrained toaspecificformat,butthevaluemustbedefinedintheISO8601
format(yyyy-mm-dd). Iftheselectlistorradiobuttonattributeisreferencedinacalculation, itsvaluewill
betreatedasaDate.
Lightningversion:
Classicversion:
Internally,theDatevaluesarestoredintheISO8601format(yyyy-mm-dd). IftheDatevalueisusedina
CalculationwiththeStringdatatype,theDatevaluewillbeformattedaccordingtothecurrentlocaleofthe
Usereditingtheconfiguration.
DateOperators
Withtheintroduction oftheDatedatatype,severaloperatorshavebeenadaptedtosupportexpressions
withDatevalues.
Dateoperation:Addition
SupportedDataTypeExpressionexamples ResultingValue
Integer {PaymentDate}+7
{PaymentDate}+{Max
Delay}ADate-anumberofdaysintothefuture;the
Integervaluemustbepositive.Example:ifthe
PaymentDateis28/07/2014 andtheMaxDelay
is14,resultingvaluewillbe11/08/2014.
String {PaymentDate}+‘abc’ AStringconsistingofthedateformatted
accordingtothelocaleoftheUsereditingthe
configuration, appendedorprependedtothe
stringvalueintheexpression,
e.g.‘28/07/2014abc’ Note:Donotappendthe
dateexpressionwithdigit(s)alone,asitwilladd
thedigitstothedateinsteadofappendingthem
tothedate.
NOTE:TheProductDesignershouldensurethat‘–None–’valuesinSelectListorRadioButton
attributesareNOTaddedtotheDatevalues.
Dateoperation:Subtraction
SupportedDataTypeExpressionexamples ResultingValue
Integer {PaymentDate}-7
{PaymentDate}-{Max
Delay}Subtractsthegivennumberofdaysfromthedate.
TheIntegervaluemustbepositive.
Date {DeliveryDate}-
{PaymentDate}Numberofdaysthatpassedbetweenthetwo
dates;iftheseconddateoperandislaterthanthe
firstone,theresultingdaycountwillbenegative.
NOTE:TheProductDesignershouldensurethat‘–None–’valuesinSelectListorRadioButton
attributesareNOTsubtractedfromDatevalues.
Dateoperation:Concatenation
SupportedDataTypeExpressionexamples ResultingValue
(AnyDataType) {PaymentDate}&7.8
{PaymentDate}&{Max
Delay}‘Paymentdate:’&
{PaymentDate}AStringconsistingofthedateandthestring
representation oftheconcatenated value,both
formattedaccordingtothecurrentUser’slocale,
e.g.‘Paymentdate:28/07/2014’ fortheUKlocale
and‘Paymentdate:28.07.2014’ fortheGerman
locale.
2.4.5Attributedefinitiontype-Lookup
ALookupAttributeisabletoassociateanycustomObjectthatyouhavedefinedinSalesforce.com, aswell
asthestandardSalesforce.com objects,withaProduct.AfterdefininganAttributeasaLookupAttribute,
thereareseveralstepsthattheConfigurator Userneedstotakebeforethelookupwillfunction.
ALookupConfigisessentiallyaplatformthatallowsaUsertospecifytheobjectthatthedatawillbetaken
from,andcreatealinkbetweentheObjectandAttributes. FormoreonthisrefertoObjectMappings,
LookupConfigsandLookupQueriessection.
TherearethreestepswhencreatingaLookupAttributedefinition:
1.CreateanObjectMapping
2.CreateaLookupConfigandassociateitwithanObjectMapping.(NotethatObjectmappingstothe
sameobjectshouldbere-usedacrossLookupConfigs.)
3.CreateAttributeDefinitionwithType:LookupandassociateitwiththeLookupConfigfromStep2.
ThefinalstepwhencreatingaLookupAttributeistoattachtheLookupConfigtotheAttribute.Thisis
donebyselectingtheLookupConfigthatyouhavedefinedfromtheLookupConfigfieldontheAttribute
Definitionscreen.
ItsdatatypeshouldalwaysbeString.
TheLookupattributevaluecanbeeither:
•anIdoftheselectedrecord(incaseofstandardpop-uporselectlistlookups)
•aCSVlistofIds(incaseofamultiplelookup)
Programmatic settingofLookupAttributes
UsercansetLookupAttribute’svaluetoanIdusinganAction,bydirectlyupdatingtheunderlyingAttribute
RecordorbytheJavascriptAPI
ProductDesignerscanperformthefollowingactions:
•SetaLookupattribute’svaluetoanIdonthedatabaserecorddirectly.Uponthenextserver-side rule
execution,theLookupattribute’sDisplayvaluewillbepopulatedwiththereferencedrecord’sName
andthelooked-uprecord’sfieldswillbeavailabletootherRulesandCalculations.
•ClearaLookupAttribute’svalueonthedatabaserecorddirectly.Uponthenextserver-side ruleexe-
cution,theLookupAttribute’sDisplayvaluewillbeclearedaswell.UseanActiontosettheLookup
Attribute’svaluetoanId.Thiswillinitiateanupdatetotheattribute’sDisplayvalueandwillloadthe
newlylooked-uprecordanditsfields.
•UseanActiontoclearaLookupAttribute’svaluebysettingittonulloremptystring.Thiswillclear
theAttribute’sDisplayvalueaswell.
•CalltheJavascriptAPICS.setAttributeValue tosettheLookupAttribute’svaluetoanId.Thiswill
initiateanupdatetotheattribute’sDisplayvalueandwillloadthenewlylooked-uprecordandits
fields.ThiswillworkregardlessoftheLookupAttributetype-dialogorselectlist.
•CalltheJavascriptAPICS.setAttributeValue tocleartheLookupattribute’svaluebysettingittonull
oremptystring.Thiswillcleartheattribute’sDisplayvalueaswell.
Programmatic settingofLookupAttributesaffectsregularLookupsandSelectListLookupsandnotMulti-
selectLookups.
ThereisaknownissuewhensettingtheAttributevaluetoanIdthatdoesnotexistinthelooked-upobject,
orthatdoesnotsatisfyotherfilteringcriteriadefinedbythequery.Theexpectedbehaviourinthissituation
istomarktheAttributeandtheConfiguration invalid,whichiscurrentlynotthecase.
Lookuprepresentation duringconfiguration
LookupAttributescanberepresented asapop-updialog,selectlistoramultiselectlookup.
Displayvaluerepresentation
Itispossibletodefinewhichfieldwillbeusedasthedisplayvalueoncetherecordisselected.Herearethe
detailshowdisplayvalueisset:
•Bydefault,the“name”fieldfromthelookuprecordwillbeused
•Ifthe“name”fielddoesnotexist,thenthe“id”fieldformthelookuprecordisusedforthedisplay
value
•Ifthe“ColumnSizeCSV”fieldcontainsthenameofthecolumnfield(Example: 5,5,,,,name )then
thevalueoftheNamefieldoftheselectedrecordwillbeusedfordisplayvalue
•Itisalsopossibletohaveonlythe“name”valueinthe“ColumnSizeCSV”field.Ifthatisthecase,all
columnswillbeproportionally sizedand“name”willbeusedforthedisplayvalue.
NOTE:TheRelationfieldwhichwantstobedisplayedinsteadoftheselectedrecord’sname
mustbewritteninlowercase.Example:TheLookuptargetsanOpportunity object,butinstead
oftheOpportunity name,youwanttodisplaytheassociatedAccount’sIndustry.Todothis,the
ColumnSizeCSVmustreferencetheAccount.Industry inlowercase,likethis:account.industry.
Selectlistlookups
IfaLookupneedstobepresentedasaselectlistratherthanapop-updialog,thecheckboxSelectList
LookupontheAttributeshouldbeticked.Optionally,MinimumInputLengthshouldbeset,aswellas
columnsizesforlistedcolumns(ColumnSizeCSV).
ColumnheaderandColumnWidthsinthelookupdropdown
TheSelectlistlookupisaveryadaptiveUIelement.Besidestheautomaticlayoutforwidthandheightit
ispossibletocontrolhowitwillbesized,incompactorwidemode.Widemodeisusedwhen4ormore
columnsexist.Compactmodeisusedwhen3orfewercolumnsexist.Ofcourse,thisbehaviourcanbe
overridden.
Herearethedetailstocontrolthewidthandcolumnsizinginthe“ColumnSizeCSV”field:
•Ifnoneofthecolumnwidthsaredeclared(“ColumnSizeCSV”fieldisempty),proportional distribution
isusedforsizing
•Ifsomecolumnwidthsareskipped(exampleCSV“2„4„10”),theskippedcolumnswillbeproportion-
allysized
•If3(orfewer)columnsareused,butthesumofthewidthsofthecolumnsthataredefinedin“Column
SizeCSV”fieldismorethan30,theextendeddropdownwillbeused
•Ifonlyonecolumnisdefinedand“ColumnSizeCSV”fieldcontainsavalueof30ormore,thenthe
extendeddropdownwillbeused
SelectlistlookupJSAPICommands
IfthereisaneedtocontroltheSelectListLookupcomponent programmatically fromJavaScript,thiscan
bedonebyusingtheJSAPI.
TheAPIisexposedintheCS.Util.SelectListLookup object.QuickhelpisavailableinthebrowserJavaScript
consolebytyping:CS.Util.SelectListLookup.help();
AvailablemethodsforCS.Util.SelectListLookup (SLL):
•CS.Util.SelectListLookup.clear(attrRef) -clearstheSLLlookupandrerunstherules
•CS.Util.SelectListLookup.init(attrRef, attrRefWithLookupRecordId, [callback]) -initialises
theSLLwiththelookuprecord.2ndparamisareferencetotheattributethatcontainstheSalesforce
Idoftherecordthatwillbeloaded
•CS.Util.SelectListLookup.open(attrRef, [searchTerm]) -opensSLLdropdown.Optionally,a
searchTermforthequerycanbeprovided.
•CS.Util.SelectListLookup.close(attrRef) -closesSLLdropdownlookupJSAPICommands
GoodPractice:ItisgoodpracticetokeepAttributeDefinitionNamesuniqueacrossProductandParent-
Child/Children Producthierarchiesinordertoenablecorrectreferencing. IfaConfiguration Screenshould
showthesame‘name’,thentheAttributeDefinition’s Labelisthebestchoice.
MobilefriendlyLookuppage
WhenselectingarecordtobeusedasthevalueofaLookupattribute,theUsersaccessingConfigurator
frommobiledevicesusingSalesforce1 wouldbepresentedwiththerecordselectionpagetailoredforthe
UsersofLightningUIondesktopcomputers. Thispagedisplaysasignificantamountofdataatonce,
requiresbothhorizontalandverticalscrollingtoseeallthedata,andworsenstheUserExperience for
mobileUsers.
Whenaccessedfromamobiledevice,theexistingLookuppageisreplacedwithapagebettertailoredfor
themobileexperience -onlythenameoftherecordisdisplayed,theadditionaldatacanbeseenbyex-
pandingtheselectionitem,andthescrollingisreducedtotheverticaldimensiononly.TheregularLightning
UIpageisstillavailablefordesktopLightningUsers.
ThecorrectLookuppagewillbeautomatically selected;however,theorgadministrator canoverridethe
usageofaparticularLookuppageforspecifiedUserAgents.ThiscanbedonebydefiningaJSONsetting
withthename‘LookupPageOverride’ whichcontainsakey-valuemap,inwhichthesignificantpartsof
theUserAgentidentification stringareusedaskeys,andthevaluesarestringsidentifyingthetypeofthe
Lookuppagetobedisplayed(Classic,Lightning,orMobile),e.g.{“iPad”:“Lightning”}.
2.4.6Attributedefinitiontype-RadioButton
WhencreatingaRadioButton,theUserhastheabilitytocreateamenuofchoices,oneofwhichmay
beselected.Eachchoiceisspecifiedindividually byselectingtheNewSelectOptionfromtheAttribute
Definitionscreen.Adisplayvalue,whichtheUserwillsee,isenteredaswellasacodevalue.Thecode
valuemaybeshorterthanthedisplayvalue,andisthevaluethattheConfigurator willusewhentheUser
specifiesaPredicateorAction.
RadioButtonscanbeofDataType:
•String
•Decimal
•Double
•Integer
•Boolean
•Date
NOTE:ThevaluesoftheRadioButton’sSelectOptionmustmatchitsDataType.Thisensures
thatanydependentcalculations willexecuteproperly.
HandlingofillegaldatatypesinRadioButtonAttributeType
Boolean:‘Yes’and‘No’aretheonlylegitimatevaluesthatcanbeused.Allothervaluesareconsidered
illegal.TheUIwillpreventtheselectionofaradiobuttonwithanyothervalueorcapitalisation variant.
Decimal:Onlyvaliddecimalnumberswithanexactscalethatmatchesthescaledefinedontheattribute
definitionarestoredinthedatabaseaslegitimatevalues.Iftherearemoredigitsthanthescale,theexcess
willbediscarded.
Integer:OnlyvalidintegersfordatatypeIntegerarestoredasvaluesinthedatabase.Decimalvaluesfor
Integerareignoredandconsidered illegal.Themainissuewithroundingdecimalvaluesisthat50%of
decimalvaluescouldberoundedtothefirstlowerintegerandanother50%tothefirsthigherinteger.This
bringsnon-consistent behaviourwiththeUIcomponent thatshouldworkwithdiscretevalues.Another
issuewithroundingdecimalsisthatitcouldgenerateanintegervaluethatisnotdefinedintheattribute
definitionselectoptionsandgenerateanon-solvable statefortheradiobuttonUIcontrolandenginelogic.
Illegalintegerdatatypevaluesarestoredtothedatabaseasnull.
WhenaRadioButtonisofthedatatypeDate,makesurethatthedateintheValueissavedintheISO
8601Dateformat(yyyy-mm-dd).
WhentheEnableNullOptionisDISABLED foraRadioButtonAttribute:
•SettinganillegaldatatypevaluetotheRadioButtondeselectsallRadioButtonoptions.TheRadio
ButtonAttributevalueisstoredasnullinthedatabaseifnoneofthevaluesaredisplayed.Ifthereare
valuesdisplayed,buttheirdataisstillconsidered illegal,thefirstvaluewillbesaved.Toavoidthis,
productdesignersshouldtakecaretofollowtheabove-mentioned rules.
•Ifnodefaultvalueisdefined,thenthefirstoftheRadioButtonOptionsispreselected whenthe
productconfiguration loads.
WhentheEnableNullOptionisENABLEDforaRadioButtonAttribute:
•SettinganillegaldatatypevaluetoRadioButtonselectsthefirstvalidvalue.Ifnoneispresent,no
valueswillbeselectedandtheRadioButtonAttributevalueisstoredasnulltodatabase.
•Ifnodefaultvalueisdefinedthennullispreselected
WhenanullvalueisselectedforaRadioButtonandtheProductConfiguration isfinished/saved, thenthe
nullvaluewillbeshownasselectedupontheconfiguration beingre-loaded.
2.4.7Attributedefinitiontype-RelatedProduct
ARelatedProductisaProductdefinitionthatcanbelinkedasachildproducttoaparentproduct.ARelated
ProducttypeAttributeisusedtoholdthereferencefromtheparenttothechildorchildrenproducts.A
RelatedProductAttributecanspecifyeitherasingle,ormultiplechildren.
Relatedproduct’snativedatatypeisString.Itsvalueisalistofchildconfiguration Idsseparatedwith
commas(aCSVlist).
TherearethreestepstocreatingaRelatedProductAttribute:
•First,theUsermustcreateaseparateproductforthedesiredrelatedproduct.Thisisnothingbuta
newProductDefinitionwithAttributeDefinitionsthatdescribethedesiredrelatedproducts.
•NextstepistoaddtheAttributeDefinitiontype‘RelatedProduct’ontheproductdefinition.
•Thefinalstepistolinkthetwoproducts.TheAttributeDefinitionscreenfortherelatedProduct
Attributeprovidestheplatformtodothis.SelecttheNewAvailableProductOptionandselectthelist
ofdesiredRelatedProducts.
TheRelatedproductmayappearontheConfiguration screenintheformofatextboxthatusesthelink
Add(Classic) ormagnifying glass(Lightning)toaddarelatedproduct(ifmaxrestrictedto1)orintheform
ofarelatedlist.
QuantityonRelatedProducts
Itispossibletodisabletheabilitytomodifyquantityintheconfiguration progressbytickingtheDisable
Quantitycheckboxontherelatedproductattribute.Notethatthismightneedtobeaddedtotheattribute
definitionpagelayout.
Ingeneral,itisnotrecommended tospecifyaRelatedProductcontainerAttributeasaLineItemitself.
IMPORTANT: WhenusingConfigurator withO&S,goodpracticewouldbetodisabletoquantity
fieldontheAttribute.ThisisbecauseO&SdoesnotcurrentlysupportQuantityonRelated
Product.
Availability ofproductoptionsforrelatedproducts
AvailableproductoptionsforrelatedproductscancontaincategoriesandProductDefinitions. Theap-
pearanceofProductCategoriesand/orProductDefinitionsforRelatedProductsiscontrolledbydifferent
criteria/fields onthe‘ProductDefinition’and‘ProductCategory’objects.
Itispossibletocontroltheappearance ofProductCategoriesandProductDefinitionsforavailableproduct
optionswith:activeflag,datetimerange,restrictaccess(forUserProfiles),eligibilityrules(currentlyonly
onAccountobject),andsequence(tosettheorderofRelatedProducts).
2.4.8Attributedefinitiontype-Selectlist
ASelectListisanattributedefinitiontypethatshowsselectlistoptionsavailableforthatlist.
ToaddselectoptionstotheSelectListattributedefinitiontype,aftertheattributedefinitionissaved,click
theNewSelectOptionbuttonintheSelectOptionsrelatedlist.
SelectListscanbeofDataType:String,Decimal,Double,Integer,BooleanoraDate.
ThevaluesoftheSelectList’sSelectOptionmustmatchitsDataType.Thisensuresanydependentcalcu-
lationswillexecuteproperly.
Considerations andLimitations
•IfValueonlystoresdecimalnumbers,thenthedatatypeshouldbeDecimalorDouble.
•IftheValueonlystoresnumbers,thenthedatatypeshouldbeInteger.TheIntegerdatatypeallows
onlySelectOptionswhosevaluecontainsintegernumbers,bothpositiveandnegative,definedasa
sequenceofdigits,withnothousandsseparator.
•IftheValuestoresacombination ofnumbersandstrings,thendatatypeshouldbeString.
•WhenSelectListisofthedatatypeDatemakesurethatthedateintheValueissavedintheISO
8601Dateformat:yyyy-mm-dd.
2.4.9Attributedefinitiontype-TextDisplay
ATextDisplayattributewillshowalineoftextontheConfiguration ScreenthattheUserwillnotbeable
toedit.Thedefaultfonttypeandformataretheonesusedthroughout Configurator. Thisisoftenusedfor
iFrames.
TextDisplay’sDataTypecanonlybeString.
ThetextthatneedstobedisplayedshouldbeenteredintheDefaultValuefieldoftheTextDisplayAttribute
Definitiondetailpage.
Ifthefonttypeandsizeshouldbechanged,pleaseconsulttheOtherLayoutFeatureschapteranditssection
onColumnStyle.
TheTextDisplayAttributeTypeshouldnotbeusedforLineItemgenerationasitisaspecialTypeofAt-
tributewithoutanactualvalue.
2.4.10Attributedefinitiontype-UserInput
AUserInputattributedefinitioncreatesatextboxintowhichtheUsercanfreelyenteratextatorder
capturetime.Anapplicationofthismaybetoenternotesorgeneralremarksaboutaclient.
AdefaultmessagemaybeenteredintotheDefaultValuefieldontheAttributeDefinitionscreen,and
thesizeoftheboxmaybealteredbyspecifyingthenumberoflinesoftextundertheheadingDisplay
Information (fieldTextInputLines).
UserInputDataTypecanbe:String,Decimal,Double,IntegeroraDate.
TheUserInput’sdatatypeshouldcorrespond tothevaluethatwillbegiventotheUserInputattribute
intheconfiguration process.IftheUserInputattributeisusedforstoringanaddress,thenitsdatatype
shouldbeString.IftheUserInputisusedfornumericvalues,thenitsdatatypeshouldbeeitheranInteger,
Decimal,orDouble.
HandlingofillegalvaluesasperDataTypeinUserInputAttribute
FornumericDataTypes(Integer,Decimal),theUXenginewilltrytocorrectenteredvaluesinUserInputin
thefollowingway:
•IfthevalueenteredintheIntegerUserInputisadecimalnumber(i.e1.23),thenitwillbecorrected
to1(inJS,itsvaluewillalsobe1),
•IfthevalueenteredintheIntegerUserInputisadecimalnumber(i.e1.52),thenitwillbecorrected
to2ontheUI(inJS,itsvaluewillalsobe2),
•IfthevalueenteredintheIntegerUserInputisaString(i.e.‘b2b’),thenitwillbecorrectedintoanull
value(novalue),
•IfthevalueenteredintheDecimal(Scale2)UserInputisanIntegernumber(i.e.1),thenitwillbe
correctedintoaDecimal1.00ontheUI(inJS,itsvaluewillstillbe1),
•IfthevalueenteredintheDecimal(Scale2)UserInputisaString(i.e.‘b2b’),thenitwillbecorrected
intoanullvalue(novalue).
Theexamplesabovearealsosusceptible tothecurrentroundingmethodsetontheConfigurator. Forthis
referto$Roundsectionformoreonroundingmethods.
2.4.11Attributedefinitiontype-Displayvalue
ADisplayValueAttributeDefinitionTypewasintroducedtooverrideotherAttributetypesinaScreenFlow,
butcanbeconsideredasaCalculation Attributewithouttheabilitytocalculateexpressions.
DisplayValue’sDataTypecanbe:String,Decimal,Double,IntegeroraDate.
OnaregularConfiguration ScreenandonScreenflow, theDisplayValueAttributetypewillbeshownas
theAttribute’slabel(orthenameoftheAttribute)followedbyitsvalueonClassicUIorAttribute’slabel(or
thenameoftheAttribute)withitsvalueunderitinLightning.
IfusedonaregularConfiguration Screen,thevaluethatneedstobedisplayedshouldbeenteredinthe
DefaultValueFieldoftheAttributeDefinitiondetailpage.TheDisplayValueAttributeshouldbeusedfor
storingliteralvaluesandforAttributeswhichshouldn’tbeeditablebytheUseranddon’tneedcalculation
expression.
SincetheDisplayValueAttributecannotperformcalculations initsDefaultValue,theSetValueaction
shouldbeusedtogetherwiththeDisplayValueattributetype.
DisplayValue’sdatatypeshouldmatchthetypeofthedatathatissetbydefaultorissetbytheSetvalue
actionforthisattribute.
PleasenotetheroundingofthenumericvalueoftheIntegerDisplayValueattribute.This isalsosusceptible
tothecurrentroundingmethodsetontheConfigurator. Forthisreferto$Roundsectionformoreon
roundingmethods.
2.4.12Attributedefinitiontype-MultiselectList
Currentlynotsupported.
2.4.13Attributedefinitiontype-PackageSlot
ThePackageSlotAttributeDefinitionTypeshouldbeindependent oftheDataTypeandcanonlybeused
withthePackageDefinitionrecordtype.
FormoreinfopleaserefertothePackagesandPromotions section.
2.4.14Attributedefinitiontype-PackageLineItem
PackageLineitemscanbesetonlyonthePackageDefinitionrecordtypeandcurrentlycanbeusedonly
viaAPI.
2.5Rules,PredicatesandActions
TheRulesengineinConfigurator providessupportforvariousbusinessscenarios.Aruleiscomposedof
predicatesandactions,wherepredicatesaretheconditions,andactionistheresultorconsequence.
Rule=Predicate+Action
Aruledefinestheconditionsunderwhichactionsareperformed. ARuleisalwaysexecutedduringcon-
figurationasattributevalueschange,andduringvalidation.ARule’sPredicatesareassessedeachtimeto
seeiftheircombinedconditionequatestotrueorfalse.IfnoPredicatesareprovidedintheRule,thenthe
conditionisalwaystrue.
ActionsthatareassociatedwithaRulewillbeindicatedtoperformforeitherthetrueorfalsecondition.
i.e.someActionswillbeperformedwhentheconditionistrueandotherActionswhentheconditionis
false.
ARulecanbeexecuted:
•Always(nocondition,nopredicate)
•Whenacondition(orsetofconditions)issatisfied.
Afterasetofattributeshasbeendefinedforacertainproduct,theymaybelinkedtogethersothecho-
senvalueofoneattributecanaffectanotherattribute’sActions.Predicatesandactionscanbecreated
independently andthenlinkedtogethertoformarule.
2.5.1Rules
ARuleisthemeansbywhichthepredicatesandactionsarelinkedtogether.Withoutthismechanism,
Configurator cannotdeterminewhichPredicaterelatestowhichActionandthereforenoactionwillbe
taken.
Rule=Predicate+Action
Eachrulemustbeactiveandmustbeassociatedwiththeactionthatwillbeperformed, oncearuleis
triggered.
EachrulecanbeassociatedwithoneormorePredicatesandoneormoreActions.AnewRuleiscreated
byselectingNewRulefromtheRulestab,nearthetopofthewindow.Therearetwotypesofrules:
•Standard
•Checkpoint
Creatingarule:
Step1in
Classic:
Lightning:
Step2in
Classic:
Lightning:
Description ofthefields
FieldName Description
ProductDefinition ProductDefinitiontowhichtheruleisassociated. Mandatory.
Active Checkbox.Aninactiverulewillnotexecuteanyactionassociated
withit.
Description Auto-populated upontheassociation betweenaruleandapredicate
oraruleandanaction,orboth.Untilthen,thisfieldwillhavethe
value‘UndefinedRule’andanyvalueenteredbytheUserwillnotbe
saved.
Logic UsefieldLogictocombinepredicatesthatruleuses.Tocombine
predicates,inthisfield,entertheRule/Predicate Association number
(hastheprefix“RP-“)andlinkwithanotherRule/Predicate
Association numberseparatedwiththeAND,ortheORoperator.
E.g.RP-36ORRP-37Asinglespaceshouldalwaysbepresent
betweentheRule/Predicate Association numberandthelogical
operator.
Grouping UsetheGroupingfieldtogroupruleswithacommondescription
placedinthisfield,thencreatealistviewforrules,andfilterthemby
theGroupingfieldvalue.
FieldName Description
Sequence Thesequenceinwhichruleswillbeexecutedatordercapturetime.
Recordtype Displaystherecordtypeselectedwhencreatingrules.
Checkpoint ruleforawaitinglookupanddynamiclookupexecution
Duringrulesexecution,alllookuprecordsanddynamicqueryresultsthatcouldnotbefoundincacheare
queuedasarequestandfetchedfromtheserverattheendoftherulesiteration.Insomecases,therules
logicmightdependonthesevaluestobepopulated,asitisnotpossibletodistinguishfromthe‘valuesare
notavailableyet’statefromthe‘noresultshavebeenretrieved’state.
Checkpoint rulesareintroducedasanewspecialtypeofrulesthatinitiateandawaittheexecutionofall
queuedlookupanddynamiclookuprequests.Placingrulesthatdependonapopulatedlookupanddynamic
lookupvaluesafterthecheckpointrulewillmakesurethatsubsequent rulescanexpectthecorrectvalues
alreadypresent.Thisallowsforsimplerrulelogicbecausetheintermediate stateofalookupbeinginitiated,
butnotcompletedyet,doesnotneedtobehandled.Also,itallowsforfewerruleiterations,yieldingbetter
performance.
However,iftheCheckpoint ruleisusedtoooften,itcanalsoreduceperformance. TheCheckpoint rule
introducesanadditionalrequest,whichmustbeexecutedsequentially, totheserverandblockstherules
executionuntiltheresultshavebeenretrieved.Incasealllookupanddynamiclookuprequestshavebeen
processedwithintheCheckpoint ruleandtherearenonewlyqueuedrequests,therequesttotheserverat
theendoftherulesiterationwillbeomitted.
ItisnotpossibletoassociatepredicatesoractionswiththeCheckpoint rule.TheCheckpoint rulewillbe
executedineachrule’siterationaccordingtothedefinedrulessequence.Incasetherearenoqueuedlookup
anddynamiclookuprequests,norequesttotheserverwillbesent.
2.5.2Predicates
Apredicateisaconditionthatmustbetrueinordertotriggertheactionassociatedwithit.
Rule=Predicate+Action
TocreateaPredicate,selectaNewPredicatefromtheAttributeDefinitionscreen,undertheheadingPred-
icatesEvaluatingThisAttribute.ApredicatecanalsobeaddedfromtheProductdefinitionpage.
Description ofthefields
FieldName Description
Subject Attributetowhichthepredicateisassociated.
SubjectReference Predicate’sDescription.
ProductDefinition Nameoftheattribute’sproductdefinition.
Evaluate Apicklistwhosevaluedetermines whatisbeingevaluated.The
valuesare:AttributeValue,AttributePrice,AttributeListPrice,
AttributeBasePrice,Opportunity, ProductDefinition,Product
Category,User’sProfile,EvaluateExpression, andConfiguration
Quantity.
FieldName Description
Operator Apicklistwhosevaluedetermines theevaluationoperator.Available
valuesare:Equals,Isnot,Isgreaterthan,Isgreaterthanorequalto,
Islessthan,Islessthanorequalto,Isoneof,Isblank,Contains,
Startswith,andEndswith.Whenusingtheoperator“isoneof”,the
valuesbeingevaluatedmustbeseparatedwithcommaswithout
spacese.g.‘10,20,30’.The“isblank”operatorisusedforevaluation
ofemptyfields.
Value Thevaluewhichwillbeevaluated.Itcanbei.e.text,number,
attributevalue,oradate.Usecurlybraces{}toreferencean
attribute.Itcanalsobeanexpressionthatisbeingevaluatedfroman
attributeprice,value,oracalculatedvalue:(15000*{GBPExchange
Rate});thenextfield,Valueisexpression, mustbecheckedinthese
cases.
Valueisexpression IndicateswhethertheValueisanexpression.
‘EvaluateExpression’ inPredicate
Besidestheevaluationofthestringvalue,predicatescanevaluateDatevalues,AttributeValuesandex-
pressionsaswell.
PredicateValue Description
Datevalue Alaterdateisconsideredgreaterthantheearlierone.{$Today}
referencecanbeusedforcomparison aswell.TheProductDesigner
shouldensurethat‘–None–’valuesinSelectListorRadioButton
attributesareNOTcomparedtoDatevalues.
Attributevalue Theattribute’snameshouldbeenclosedincurlybracesandValueis
expressionticked.
Expressions Example: {A date attribute} + 10 .Fortheattribute‘Adate
attribute’withthevalue‘2016-09-19’ theexpressionwillDatethe
value‘2016-09-29’.
Anewvalueof“EvaluateExpression” isnowavailableinthe“Evaluate”selectlistfield.
If“EvaluateExpression” isselected,thenthePredicateevaluatesbasedsolelyonthevalue,andtheend
resulthastobeoftypeBoolean.
IntheValuefieldofanEvaluateExpression predicate,theUserdefinestheconditionwhichneedstobe
metsothattheactionwillbeexecuted.
$Package,$PackageSlot and$Package.PackageLineItemName.field expressions areusedasvalueswhich
willbecomparedwithadefinedvalueoranotherexpression.
AlistofPackagefieldsthatcanbeusedinanexpression:
•id
•name
•status
•definitionId
•definitionName
•productFamily
•billingFrequency
•contractTerm
•contractTermPeriod
•recurrenceFrequency
AlistofPackageLineItemfieldsthatcanbeusedinanexpression:
•name
•basePrice
•price
•listPrice
•discountType
•isLineItem
•lineItemDescription
•isRateLineItem
•lineItemSequence
•isRecurring
AlistofPackageSlotfieldsthatcanbeusedinanexpression:
•id
•name
•definitionId
Alistofsupportedoperatorswhenusing‘EvaluateExpression’:
•equals‘==’
•isnot‘!=’
•isgreaterthan‘>’
•isgreaterthanorequalto‘>=’
•islessthan‘<’
•islessthanorequalto‘<=’
•startswith‘->’
•endswith‘<-’
•isblank‘>-<’
AnewcustompageforEvaluateExpressionhasbeenintroduced, onwhichonlyEvaluateandValuefields
arevisible.
NOTE:UsingdynamiclookupstofetchavalueisnotsupportedinEvaluateExpression predi-
cates.
Valueexamples:Expressioncomparedwithadefinedvalue:
{$Package.status}==Incomplete
{$PackageSlot.name}==PckgSlot Attribute 2
{$Package.PLI1 Attribute.price} < 100
Expressioncomparedwithanexpression(valueofattribute):
{
$Package.contractTermPeriod} >= {Enter contract term Period}
{$PackageSlot.id}=={This Package Slot ID}
{$Package.PLI1 Attribute.basePrice} != {Enter PLI1 Attribute basePrice}
NOTE:Duetoaknownbug,pleaseusethefollowinglogicwhenevaluatingtheCheckboxat-
tributetype:
•IfaruleshouldexecuteonlyifaCheckboxattributeisticked,usetheOperatorequalswiththeValue
‘Yes’(withoutquotationmarks)
•IfaruleshouldexecuteonlyifaCheckboxattributeisnotticked,usetheOperator‘isnot’withthe
Value‘Yes’(withoutquotationmarks)
Thiswillensurethattheruleexecutesasexpected.
Rule/Predicate association
Apredicateshouldbeassociatedwitharule.
Tocreatetheassociation, openaruledetailsscreenandclicktheNewRule/Predicate Association button.
SelecttherequiredPredicatefromthelookupprovided.
IfarulehasmorethanonePredicateassociatedwithit,thenthedefaultlogicis‘AND’i.e.boththePredicates
mustevaluatetotruefortheactiontobetriggered.Configurator alsoallowsthe‘OR’operatorandthe
‘NOT’operatorisalsosupported. ThismustbespecifiedintheLogicfieldontheRuleDetailscreenusing
the‘Rule/Predicate Association’ name.
TheRuleDescription isautomatically updatedoncethelogicissaved.
NOTE:TheORconditionmayalsobeusedinconjunction withthe‘AND’conditionbyusing
bracketstoseparatethelogic.Anexampleis:(RP-36ORRP-37)ANDRP-91
NOTE:TheNOToperatorcanbeappliedtoasinglepredicateorlogicalcombination ofpredi-
catesbyencapsulating thepredicatesinbrackets.Asinglespaceshouldbepresentbetween
twooperatorsiftheseareusedconsecutively. Example1:RP-1ANDRP-2ANDNOTRP-3;
Example2:NOT(RP-1ORRP-3);Example3:NOTRP-1;Example4:NOT(RP-1)
2.5.3Actions
AnActionisexecutedwhenasetofpredicatesevaluatetotrue.
Rule=Predicate+Action
Anactioncanbe:
•aConfiguration LevelactionthatiscreatedonaProductDefinition
•anAttributelevelactionthatiscreatedonanAttributeDefinition
ThefollowingscreenisgeneratedbyclickingNewActionforbothConfiguration LevelActionsandAttribute
LevelActions.ItshowsasummaryofthedifferentrecordtypesofAction,andallowstheUsertochoose
oneofthem.
Classic:
Lightning:
AfterselectingtheRecordTypeoftheAction,theUserispresentedwithascreenthatvariesdependingon
therecordtypechosen.EveryActionhasafieldcalledSequence.Thenumericvalueinthisfielddetermines
thesequenceinwhichactionswillbeexecutedwithintherule.Foradetailedexplanation ofthedifferent
Actionrecordtypes,pleaserefertothe‘Actiontypesexplained’section.
Selectingamodification targetarea
Aruleactioncanbedeclaredtomodifyeitherthedatamodel(Configurations, Attributes,and/orAttribute
Fields),orthecurrentlydisplayedUI.Thedeclaration ismadebysettingthevalueofthe“ModifyTarget”
fieldontheActionrecord.Thedefaultvalueis“Model”.
Duringtheconfiguration initialization, andwheneverthedatamodelischanged(e.g.whenanAttribute
valueismodified),actionstargetingthemodelareevaluated,andUIactionsareskippedonfirstexecution.
WhennavigatingbetweenscreensofthecurrentConfiguration, onlyactionstargetingtheUIareevaluated.
Rule/Action association
Aruleshouldbeassociatedwithatleastoneaction.Todothis,clickontheNewRule/Action Association
ontheRuledetailPage.Onceopened,thewindowwillpresent:
•alookuptoanActiontobeassociatedwiththerule
•executiontypewhichallowstosettheif-elselogicforexecutionofactionbasedonpredicatestate-
ment
•sequenceinwhichitwillbeevaluated
2.5.4Actiontypesexplained
Actiontype-MarkConfiguration Invalid
ThisactionwillrendertheConfiguration asinvalidwhenitexecutes,andisusefulinpreventingConfigura-
tionsthatgoagainstbusinessrules,butwherenoneoftheotheractionrecordtypesareapplicabletothe
situation.
NOTE:OnlyoneMarkConfiguration Invalidwarningmessageisshownatonetimewhiledis-
playingtheWarningmessage.Assoonasoneofthemisresolved,thenextoneinthequeue
isshowninawarning.
Specialcharacterssuchas‘(singlequotes)mustbeescapedwitha\(backslash) inMarkConfiguration
Invalidmessagesaswell.
ThewarningmessagethatisdisplayedontheProductConfiguration editpageisnowtranslatable. The
customlabelisconfiguration _There_are_validation_errors.Thelabelwilltakethetranslationofthecurrent
userlocaleduringtheProductDefinitioncompilation.
Actiontype-SetRecurrence Frequency
ThisActionrecordtypedetermines thefrequencyofrecurringLineItems.Thiswilloverridethedefault
Recurrence FrequencyontheProductDefinition.Thereareseveralfrequencies thatcanbechosen.The
‘Value’fieldoftheActionacceptstheworde.g.Annualorthecorresponding numberoftimesperannum
thattheLineItemwillappear.Belowarethevaluesthatcanbeentered:
String Integer
Annual 1
BiAnnual2
Quarterly 4
Monthly 12
Fortnightly 26
NOTE:Alldescendant ProductConfigurations (Children,Grandchildren, etc.)willinheritthe
Recurrence Frequencyfromtheroot(Parent)ProductConfiguration. Keepthisinmindasitis
reflectedontheBasketDetailPage(alldescendant ProductConfigurations usetherootRecur-
renceFrequencyvalueforcalculation) intheformoftheamounts(TotalPriceandTotalContract
Value)beingcharged.
Actiontype-RequireDataRefresh
Notinuse.
Actiontype-SetBillingFrequency
ThisactionwillsetthebillingfrequencyofrecurringlineitemsonthisAttribute’sConfiguration. Ifthebilling
frequencywasalreadysetonProductDefinition,thisactionwilloverrideit.
Thebillingfrequencycanbesettothefollowingvalues:
String Integer
Annual 1
BiAnnual2
Quarterly 4
Monthly 12
Fortnightly 26
Actiontype-SetContractTerm
TheactionSetContractTermwillsettheContractTermagainstaConfiguration. IfthereisaDefaultContract
TermsetonaProductDefinition,thisactionwilloverrideit.TheContractTermisusuallyenteredintheform
ofanumber.
INFO:ThenumberofaContractTermandavalueintheContractTermPeriodactuallyformthe
contract-binding period.
Example:‘2’intheContracttermand‘Month’intheContractTermPeriodrepresentsthecon-
tractbindingfor‘twomonths’.
NOTE:Alldescendant ProductConfigurations (Children,Grandchildren …)willinherittheCon-
tractTermfromtheroot(Parent)ProductConfiguration. Keepthisinmindasitisreflectedon
theBasketDetailPage(alldescendant ProductConfigurations usetherootContractTermvalue
forcalculation) intheformoftheamounts(TotalPriceandTotalContractValue)beingcharged.
Actiontype-SetContractTermPeriod
TheactionSetContractTermPeriodwillsettheContractTermPeriodagainstaconfiguration. Ifthereisa
DefaultContractTermPeriodsetonaProductDefinition,thisactionwilloverrideit.
NOTE:Alldescendant ProductConfigurations (Children,Grandchildren …)willinherittheCon-
tractTermPeriodfromtheroot(Parent)ProductConfiguration. Keepthisinmindasitisreflected
ontheBasketDetailPage(alldescendant ProductConfigurations usetherootContractTerm
Periodvalueforcalculation) intheformoftheamounts(TotalPriceandTotalContractValue)
beingcharged.
TheContractTermPeriodcanbesetforeitherofthefollowingvalues:
String Integer
Annual 1
BiAnnual2
Quarterly 4
Monthly 12
Fortnightly 26
Actiontype-SetConfiguration Name
ThisactionallowstheusertosetthenameoftheConfiguration dynamically usingcurlybraces{…}to
referenceanattributeinthedefinition.ThisnamegiventotheProductConfiguration willthenappear
ontheProductBasketdetailpage.ThisActionisarbitrarilyattachedtoanyAttributewithinaProduct
Definition.
Theconcatenation of‘dynamicvalues’withfixedvaluesisachievedbyusing&‘‘&.Singlequotesareused
toencapsulate ‘plain’text.Thespacebetweenfirstampersands ismandatory.
Example:{PrimaryRouter}*{LineSpeed}&‘‘&‘AndText’
Thesameeffectcanbeachievedbyusingdoublequotesaswell,andreplacingtheampersand withaplus
sign(+).
TheeffectoftheSetConfiguration NameagainsttheRelatedProduct(ProductConfiguration), isvisibleon
theConfiguration screenandontheProductConfiguration DetailPage.
Actiontype-SetProductFamily
Theactiontype‘SetProductFamily’setstheProductFamilytoavaluedetermined intheValuefieldofthe
action.TheProductFamilywillbethesameforallattributeswithinthesameConfiguration.
AProductFamilycanbesettoanystring,allowingbettercontrolovertheprocessandenablingfiner-
grainedforecasting capabilities.
IfnoproductfamilynameissetfortheProduct,aproduct’sdefinitionnameisusedtopopulatetheProduct
Familyfield.
SetProductFamilyactionwillhaveaneffectonaLockedProductConfiguration.
Actiontype-ExecuteJavaScript
Whenexecuted,thisactionwillexecuteacustomJavaScriptcodeprovidedintheJavaScriptbox.
MakesureyourespectnumericformattinginCalculations whendoingJavaScripttosetoperationswith
decimalnumbers:
•Ifaliteralnumericvalueusedincalculationisinrange[-1,1],makesureitiswrittenwithaleading
zero
•Ifnumericformattingisnotrespected,theexpressionmightnotbeevaluatedproperly.
Actiontype-DisplayInfoMessage
Whenexecuted,thisactionwillsimplydisplayaninformative messageatthetopoftheconfiguration
screen.
ThevalueenteredinfieldValuewillbeshowntotheSalesUserwhenactionistriggered.
IfmorethanoneInfoMessagesaresatisfiedatonce,allofthemwillbeshowntogetherinthesingleInfo
messagebox.Assoonasoneofthemis‘satisfied’,itwillbesimplyremovedfromtheinfomessagebox.
Specialcharacterssuchas‘(singlequotes)mustbeescapedwitha\(backslash) inInfomessagesaswell.
Actiontype-AddattributetoLineItems
Whenexecuted,thisactionwilladdanattributetotheLineItemsthatappearontheProductBasketDetail
Screen.
ALineItemhasadefaultdescription of‘EMPTY’.Tochangethis,adescription mustbeenteredinthe‘Line
ItemDescription’ fieldontheAttributeDefinitiondetailpage.
Lineitemswillalsocarryaprice,providingonehasbeendefined.
Actiontype-ConstrainListValue
WhenanAttributeisaSelectListorRadiobutton,itissometimes usefultorestricttheavailableselect
optionsthatareavailabletoaSalesUserdependinguponthescenariothattheyfindthemselves in.Once
thisrecordtypeisselected,theUsersavestheactionandclicksonthe‘AvailableSelectOptions’button.
ThistakestheUsertoscreenwheretheycandefinetheoptionsthattheywishtohaveavailable.
NOTE:Ifyouwanttoreleasetheconstraint(restorethelisttoitsoriginalsetofselectoptions),youhaveto
applyanother‘Constrainlistvalues’actionwiththefulllistofoptions.
Actiontype-DisableAttribute
WhenthisActionexecutes,theAttributethatitistargetingwillbegreyedout,willcarrynovalueanda
Userwillbeunabletoeditit.Thistypeofactionisusefulwhenitcollectsinformation relatingtoanother
attribute.
NOTE:WhentheDisableAttributeisused,theAttributewon’tbelistedamongLineItems(if
declaredaLineItempreviously), andwon’tbeactive.ButitwillkeepitsValue(DisplayValue
willbe,however,inamajorityofAttributetypes,removedfromtheConfiguration Screen).
TheDisableAttribute(andMakeAttributeReadOnly)actionwillbeexecutedeachtimeaconditionis
satisfied.Assoonastheconditionstopsbeingsatisfied,itwillreleasetheAttribute(itwillbecomeeditable
ontheUIagain).
Actiontype-MakeAttributeMandatory
ThisActionwillturnapreviouslyoptionalfieldintoarequiredfield.
Actiontype-MakeAttributeOptional
ThisactionwillturnanAttributethataUserhasspecifiedasrequiredontheAttributeDefinitiondetailpage
intoafieldthatisnotrequired–theoppositeof‘MakeAttributeMandatory’.
Actiontype-MakeAttributeReadOnly
ThisActionwillmakeSelectLists,UserInputAttributesandRelatedProductAttributesreadonly.Itdiffers
fromaDisableAttributeActioninthattheAttributewillstillcarryavalueandthisvaluewillbedisplayedon
screentoaSalesUser.However,theSalesUserwillnotbeabletoeditthevalueofthatattributemanually.
NOTE:WhenMakeAttributeReadOnlyisusedagainstanAttribute,theAttributewillbelisted
amongsttheLineItems(ifdeclaredasaLineItempreviously), andwillbeactive–asopposed
totheDisableAttributeaction.ItwillalsokeepitsValue(theDisplayValuewillbe,however,in
amajorityofattributetypesremovedfromtheConfiguration Screen).
TheMakeAttributeReadOnly(andDisableAttribute)actionwillbeexecutedeachtimeaconditionis
satisfied.Assoonastheconditionstopsbeingsatisfied,itwillreleasetheAttribute(itwillbecomeeditable
ontheUIagain).
Actiontype-RemoveAttributefromLineItems
AfteranAttributehasbeenaddedtotheLineItemsforaProductConfiguration, itcannotberemovedunless
thisactionisused.Thisistopreventerrorsinpricingthatmayotherwiseoccur.TheRemoveAttributefrom
LineItemsactionmustbeusedtoremoveitfromthelistofLineItems.
Actiontype-SetLineItemSequence
TochangetheorderinwhichLineItemsappearontheProductConfiguration detailscreen,thisActionis
used.IftheLineItemSequencewassetonAttributedefinition,thisactionwilloverrideit.
Actiontype-SetPrice
ThisActionisoneofthethreewaysthataUseroftheProductConfigurator hasattheirdisposaltosetthe
priceofanAttribute.Aformulamaybeenteredintothe‘Value’fieldandAttributereferencesmayalsobe
used.Ifaformulaisused,thenthe‘Valueisexpression’ boxmustbeticked.
Actiontype-Setvalue
ThisactioncanbeusedtosetthevalueofanAttribute.Ifthepredicatelogicoftherulethatthisactionis
attachedtoevaluatestotrue,thenthevaluethattheAttributeholdswillalwaysbethevaluespecifiedin
theSetValueActionevenif,forexample,aSalesUsertriestochangeaUserInputAttributevaluethatis
setbyarule.ThisisbecauserulesarealsoevaluatedwhentheFinishbuttonisclicked.
Actiontype-SetValueofAttributeField
TheactionSetValueofAttributeFieldwillsetthevalueforthefieldsetuponAttribute.OneachAttribute,
youcanaddafield,calledAttributeFieldDefinition.Thisfieldcanhaveadefaultvalue,oritcanbeassigned
withanaction:SetValueofAttributeField.
INFO:WhenaddingAttributeFieldDefinitiontoanAttributedefinition,makesureitsnameis
writtenwithoutspaces,otherwisetheactionSetValueofAttributeFieldwillnotwork.
NOTE:TheactionSetValueofAttributeFielddoesnotworkonTextDisplayandMultiSelect
listattributedefinitiontypes.
SetValueactiontargetingaRadioButtonattributedisplayedtwiceondifferentScreenflow Sectionswill
affectonlyoneinstance/appearance oftheRadioButtonattribute.
Actiontype-SetListPrice
ActionSetListPriceisbeingusedtosettheAttribute’slistprice(thepricebeforethediscountisapplied).
Thevaluecanreferencethevaluefromapricingmatrixorafixedvalue.Inordertoapplyadiscountona
certainattribute,usethisactionincombination withSetDiscountTypeandSetPrice.
ToreadmoreabouttheDiscountfeature,refertotheModelDiscountchapter.
Actiontype-SetDiscountType
TheactionSetDiscountTypeisusedtosetthetypeofdiscountappliedtothelineitem.Itcanbeanamount
orapercentage. InordertoapplyadiscountonacertainAttribute,usethisactionincombination withSet
ListPriceandSetPrice.
Thevalue(amountorpercentage) canalsobereferencedfrompricingmatrixintoa‘ShadowAttribute’and
usedfortheaction.
TheSetPriceactionwillsettheSalespriceofthelineitem,whiletheSetListPricerepresentsthediscounted
price.Configurator usesbothamountstocalculatethedifferenceanddisplaythediscountinapercentage
orinanamountappliedonthelineitemontheBasketDetailpage.
ToreadmoreabouttheDiscountfeature,refertotheModelDiscountchapter.
Actiontype-SetPackageField
The“PackageProductDefinition”supports2attributedefinitiontypes:PackageSlotandPackageLine
Item.Usingthe“SetPackageField”action,theUsercansetthevalueoffieldsonthePackageandPackage
LineItem.
AlistoffieldswhichcanbesetonaPackageConfiguration:
•name
•productFamily
•billingFrequency
•contractTerm
•contractTermPeriod
•recurrenceFrequency
AlistoffieldswhichcanbesetonaPackageLineItem:
•price
•listPrice
•discountType
•isLineItem
•lineItemDescription
•lineItemSequence
ArulewithSetPackageFieldactioncanbecreatedonanyProductDefinitionwhichisdefinedasan“Avail-
ableProductOption”onaPackageSlotofanotherPackageDefinition.
TheTargetProductfieldisamandatoryfieldforanewaction.IntheTargetReferencefield,theUserdefines
whichpackagefieldwillbeset.
Actiontype-SetQuantity
Thisactionisusedtosetthequantityofthetargetproducttothedefinedvalue.ItworksagainsttheProduct
definitiondefinedinitstarget.
2.6ObjectMappings,LookupConfigs,andLookupQueries
Datafromallobjects,standardorcustom,canbereferencedusingLookupConfigs.Thefirststepistomap
theobjectssotheLookupConfigscanusethemappeddata.Lookupqueriesareusedtonarrowdownthe
retrievedrecordsfromtheobjectmappingortodisplaydatacapturedfromotherAttributes.
NOTE:Thereisaknownissue(BUG-08403) withobject/field mappingsreferencing “Record-
Type.Name” (orsomeotherstandardobject-related field).
Arelatedissueexistsaswell-BUG-06840.
Aworkaround shouldbeusedinstead-anewformulafieldonthequeriedobjectwhichcon-
tainsthevalueoftherelatedfield.
E.g.Createa’RecordTypeName __c’formulafieldwhichcontainsthe‘RecordType.Name’ value,
whichisthenusedinfieldmappings/dynamic lookups.
2.6.1ObjectMappings
Configurator usestheObjectmapasamediumtoreferencedatafromanyobject.Withanobjectmap,it
ispossibletomapselectedfields.
Objectmappingsareusedinlookupconfigs(thatcanbeusedinlookupattributes)andotheractionsthat
requiresomedatafromanon-Configurator.
Whenaproductdefinitioniscreated,anewobjectmappingiscreatedautomatically. Thatobjectmapping
isalreadylinkedtotheopportunity object,andthereforecanbeused.Tocreateanadditionalnewobject
mapping,usetheObjectMappingtab.Thefieldsarefilledinasdescribedbelow.
Classic:
Lightning:
Thefollowingtableoffersdescriptions offieldsonObjectmappingheadershownintheimageabove:
FieldName Description
FromType TheAPInameoftheobjecttobemapped.
ToType Whencreatinglookups,alwaysusemap.
ObjectMappingNameArbitraryobjectmappingname.
Verified Setautomatically iftheobjectmappingisavalidobject.
ThenextstepistoaddfieldsthatwillbereferencedintheConfigurator usingthisobjectmap;usetheField
Mappingsectionforthis.
Classic:
Lightning:
Thefollowingtableoffersdescriptions offieldsonFieldmappingsshownintheimageabove:
Field Description
FieldMappingName Arbitraryfieldmappingname.
ObjectMapping ObjectMappingnametowhichtheFieldMappingbelongsto.
FromField TheAPInameofthefieldonthemappedobject.Pleasenotethat
Configurator fields(i.e.fieldsbelongtotheConfigurator package)
mustbefullyqualifiedusingthecscfgaprefix.IncaseofIdand
Namefieldmapping,itisagoodpracticetomapthemlowercase.
The’FromField‘mustusethesuffix__candreplaceanyspaceswith
anunderscore.
ToField Nameofthefieldintowhichthevalueofthefieldlistedinthe‘From
field’willbemapped.
Sequence Setsthesequenceforthedisplayofmappedfields.Themapped
fieldsaredisplayedinanincreasingorderfromlefttorightonthe
lookupwindow.
Thelistofresultsreturnedbylookupqueriesasfilterscanbesortedbyintroducing newcustomfieldsin
theFieldMappingsObject:
•Sort
•SortSequence
Sortshouldbeapicklistfieldwiththefollowingoptions:
•None
•ASC-NULLS _FIRST
•ASC-NULLS _LAST
•DESC-NULLS _FIRST
•DESC-NULLS _LAST
Thequerywillusethisfieldforsortingvaluesinthedirectionspecified.SortSequenceshouldbeaNumber
fieldwhichprovidesthesequenceforsortordering.
Forexample,considertwofields-NameandNumberOfEmployees. FieldNamehasafieldmappingthat
specifiesSortasASC_NULLS_FIRST andSortSequenceas2.FieldNumberOfEmployees hasafieldmapping
thatspecifiesSortasDESC_NULLS_LAST andSortSequenceas1.
Theresultsfromthelookupquerywouldbesortedinthefollowingorder:1.ByNumberOfEmployees, in
descending order,withnullvalueslistedlast2.ByName,inascendingorder,withnullvalueslistedfirst
TheNULLSFIRST/LAST optionsdon’tworkforthePicklisttype(Salesforce limitation).WhenASCNULLS
LASTisselectedintheSortfield,inFieldMapping,thenNULLSaredisplayedfirst.WhenDESCNULLS
FIRSTisselected,thenNULLSaredisplayedlast.
Onceobjectmappingshavebeencreated,theusercancreatealookupconfigtoassociatethemapped
objectandmappedfieldsonthatobjectwiththelookupquery.
2.6.2LookupConfig
OncedatahasbeenretrievedwithanObjectMapping,alookupconfigshouldbecreated.
TocreateaLookupConfig,attachtheobjectmappingtotheListColumnsandSearchColumnsandenter
theAPInameofthecustomobjectinthe‘Object’field.BelowisthescreengeneratedwhenanewLookup
Configiscreated.
Thefollowingtableoffersdescriptions ofLookupConfigfields:
Field Description
Name Anarbitrarynameforthelookupconfig.
Object APInameoftheobjecttobedisplayedinthelookup.Mustmatchthe
APIobjectusedinObjectmappingassignedtotheLookupConfig.
AllowQuickCreate Ifchecked,displaysaNewbuttononthedialogsoUserscancreate
anewiteminsteadoflookingupanexistingone.
QuickCreatePage Visualforce pagetobedisplayedwhentheUserclickstheNew
button(seeabove).
EnhancedLookupEnabled Ifchecked,displaystheindividualfieldsfortheUsertofilteron.
Field Description
Filter AspecificLookupQuerytoapplycriteriatotheobjecttobelooked
up.
Lookupcustomisations
implementationNameoftheclassthatextendscscfga.ALookupSearch andisused
toreturnasetofrecordsthatwillbedisplayedinthelookup.Used
whentheUserneedsmoreflexibilityinselectingrecordsfromthe
database.Formoreinfo,refertotheCustomized Lookupssection.
ObjectMapping ObjectMappingsdefiningthelistandsearchcolumnsforthelookup
dialog.
ListColumns Columnsdisplayedinthelookupdialog.Listcolumnscannotbe
referencedincalculationattributes.
SearchColumns Columnsthatwillbesearchedwhentermsareenteredinthesearch
fieldofthelookupdialog,andarealso‘returnable’ bythecalculation
attributes.
NOTE:Itisbestnottohaveacross-reference betweentheLookupConfigsusingthesame
LookupQueryasafiltersinceitwillblockthecompilation oftheProductDefinitionusingthe
LookupConfig.Inthatcase,itwouldbebestthatbothquerieshavetheirownLookupConfigs.
IMPORTANT :Avoidhavingmultiplelookupconfigsofthesamenamesinceitcanleadtoincor-
rectdatabeingretrievedbytheconfig.
Oncealookupconfigisassociatedwithanobjectmapping,itcanthenbeassociatedwithalookupattribute
definition.
Theresultoftheobjectmappingandthelookupconfigisvisibleduringproductconfiguration:
Classic:
Lightning:
Columns(Listcolumns)aredisplayedaccordingtothesequencesset.Resultlistscanthenbesearched
usingthesearchbox.ThesearchboxcanonlysearchthroughfieldslistedintheSearchcolumns.Ifthe
EnhancedLookupEnabledcheckboxisticked,thenthelookupwindowwillcontaintheFilterssection:
Classic:
Lightning:
NOTE:Settinglistcolumnsdoesnotreflectwhenusingamultiselectlistlookup.Orderingof
columnswithinamultiselectlistlookupisdefinedbythesequenceofthefieldinthe‘lookups’
fieldmappings.
QuickCreatePageexample
AVisualforce pagecanbesuppliedtobeaccessedinthepop-uplookupwindowtocreateanewrecord
ofthetypebeinglookedup.Thisfeatureiscalled‘QuickCreate’.Inordertoenablethequickcreatefeature
foralookup,aQuickCreateVisualforce Pageforthelookeduprecordshouldbecreated,andthecheckbox
‘AllowQuickCreate’ontheLookupConfigmustbeticked.Thenameofthepageshouldbeenteredinto
the‘QuickCreatePage’fieldonthelookup.Here’sanexampleofasimpleVFPagethatcanbeusedasa
QuickCreatePageonaLookup:
<apex:page controller="QuickCreateAccountController" tabstyle="Account"
sideBar="false" showHeader="false">
<apex:form>
<apex:includeScript value="{!$Resource.cscfga__jQuery_1_4_2_min}" />
<apex:includeScript value="{!$Resource.cscfga__cs_messaging}"/>
<apex:pageBlock id="pageBlock">
<apex:pageBlockButtons location="bottom">
<apex:commandButton action="{!save}" value="Save"/>
<input type="button" onclick="window.history.go(-1); return false;"
value="Cancel" class="btn" />
</apex:pageBlockButtons>
<apex:pageBlockSection title="Account Information" id="pageBlockSection">
<apex:pageMessages />
<apex:inputField value="{!Account.name}" />
</apex:pageBlockSection>
</apex:pageBlock>
</apex:form>
</apex:page>
Here’sanexampleofitscontroller:
global class QuickCreateAccountController {
public Account account { get; private set; }
public QuickCreateAccountController () {
Map<String, String> pageParams = ApexPages.currentPage().getParameters();
Id id = pageParams.get('id');
String SearchName = pageParams.get('searchValue');
String attributeValues = pageParams.get('attributeValues');
attributeValues = EncodingUtil.urlDecode(attributeValues , 'UTF-8');
// extract values from attributeValues (note: attribute key value pairs are
// delimited with '|' i.e. 'attr1=value1|attr2=value2')
account = (
(id == null)
? new Account(Name = SearchName)
: [select Name, Phone, Industry from Account where Id = :id]
);
}
public PageReference save() {
try {
upsert(account);
} catch(System.DMLException e) {
ApexPages.addMessages(e);
return null;
}
// After Save, navigate to the default view page:
String lookupId = pageParams.get('lookupId');
String prodDefId = pageParams.get('productDefinitionId');
String attributeValues = pageParams.get('attributeValues');
PageReference page = new PageReference(
'/apex/cscfga__Lookup?attributeValues=' + attributeValues
+ '&excludeIds=&lookupId=' + lookupId
+ '&searchValue=’ + Account.Name
);
return page;
}
}
NOTE:Theuserwillalwaysberedirectedtothelayouttheyareusinguponreturningfroma
quickcreatepage.
2.6.3LookupQueries
Lookupqueriescanbeusedasafilterfordataretrievedfromobjectmappings,butcanalsobeusedasa
keypartofthe‘Dynamiclookups’.
ALookupQuerymaybeusedtoobtainadatavaluefromanobjectinSalesforce. ItdiffersfromaField
Mapping,i.e.theLookupQueryisabletotakeanattributevalueanduseittosearchforapieceofdatain
anobjectanduseitdirectlyinaformula.Anexampleapplicationwouldbetosetapriceusingthevalue
giveninanattribute(e.g.Location=Paris)andthecorresponding datatakenfromtheobject.
ThereareseveralstepstosettingupaLookupQuerythataredetailedbelow.
CreatingaLookupQuery
AnobjectmappingandalinkedLookupConfigshouldexistbeforecreatingaLookupQuery.
CreateanewLookupQueryandlinkitwiththeLookupConfig.Thescreenbelowisgeneratedifanew
LookupQueryiscreatedinthisway.
Classic:
Lightning:
Thelookupquerynameisarbitrary.
NOTE:AlthoughthereisnovalidationontheLookupQueryName,Configurator references
lookupqueriesbyname.Itisnecessarytoensureitsuniqueness acrosstheorg.Thiswill
ensureappropriate recordretrievalwithDynamicLookups.
LogicisusedforcombiningLookupCriteriausingthelogicaloperators(AND,OR).Thenextstepistocreate
theLookupCriteria.ALookupQuerycanhaveoneormorecriteriathatnarrowdowntheresultsretrieved
withobjectmapping.
Createalookupcriterion
ALookupCriterionspecifiesafilterusedtonarrowdowntheLookupQueryresults.Thefollowingimage
showsanexampleofaLookupCriterion.
Classic:
Lightning:
Note:Thevaluemustnotbeenclosedinsinglequotes.
Bydefault,theQueryOptimization valueissetto“Don’trunqueryifValueisnull”,whichmeansthatthe
querywillnotrunandwillnotreturnanyresultsincaseswheretheLookupCriterionValueisresolved
toanullvalue.Ifthefieldvalueissetto‘Alwaysrunthequery’ornotsetatall(None),thebehaviouris
unchanged.
INFO:ALookupCriterioncannotbesavediftwofieldswiththesamenameexistonacscfga
packagedobject(onewithandtheotherwithoutthecscfgaprefix).
Thefollowingtableoffersdescriptions ofavailableLookupCriterionOperators:
Operator Description
equals trueifthetwovaluesareequal
isnot trueifthetwovaluesarenotequal
isgreaterthan comparison oftwovalues-trueifthefirstvalueislargerthanthe
secondone
Operator Description
isgreaterthanorequalto comparison oftwovalues-trueifthefirstvalueislargerorequalto
thesecondone
islessthan comparison oftwovalues-trueifthefirstvalueislessthanthe
secondone
islessthanorequalto comparison oftwovalues-trueifthefirstvalueislesserorequalto
thesecondone
contains comparison oftwostringvalues-trueifthefirstcontainsastring
providedinthesecond
isin trueifthefirststringvalueiscontainedinthesecondstringvalue
isnotin trueifthefirststringvalueisNOTcontainedinthesecondstring
value
AtthetimeofsettingupLookupCriteriausingtheseoperators,atriggerchecksthattheoperatorshave
beenappliedtovalidcases,byevaluatingFieldTypeontheoperands.
INFO:WhenevaluatingaCSVlisttheremustnotbeanyspacesbetweenvalues:ValueA,Value
B,ValueC.Thevaluesmustalsonotbeencasedinsinglequotes.
Multi-select issupportedinLookupCriterioninthefollowingway:
•equals-willreturntrueiftheentirevalueisthesameasanyoneinthemulti-select options
•isnot-willreturntrueiftheentirevalueisnotsameasanyinthemulti-select options
•contains-willreturntrueifoneofthevaluesinthemulti-select optionsmatchestheoneprovided
NOTE:Multi-select optionsmustnotbeinthefirstplaceintheListColumnmappingonthe
LookupConfig.
TheValueinCriteriacanbeavalueofacertainattributeatordercapturetimeaswell.Whenusingthe
valueofanotherattributeasthevalueforcomparison, thenameoftheattributedefinitionmustbeenclosed
withcurlybrackets{},andthecheckboxValueisAttributeReferencemustbeticked.Referenced attributes
insidelookupcriteriacancontainalltypesofspecialcharacters(e.g.,singlequote),exceptcurlybracketsand
theescapecharacter(backslash) followedbyanyothercharacterbesidestheescapecharacter(backslash)
duetoaknownbug.
LookupQueryUsage
ALookupQuerymaybeusedinseveralsituations,butthesamesyntaxmustalwaysbeusedlikeso:
{$Lookup(Name of Lookup Query):API_name_of_field_in_object__c}
ThisnotationiscalledDynamicLookupandwillbeexplainedinthenextsection.
SomesituationswheretheDynamicLookupnotationcanbeusedinare:
•UsingaSetValueActioninaRuletosetthevalueofaUserInputattribute
•UsingaSetPriceActioninRuletosetthepriceofanattribute,givensomecondition(s)
ItisgoodpracticetoassociateeveryLookupQuerywithatleastoneattributethatreferencesit.Thiswill
ensureeasiernavigationandthat,duringexport,thequeryisincludedintheJSONorXML.
IftheassociatedLookupConfigisnotusedanywherewithintheProduct,associateitwiththeAttribute
DefinitionthatusestheLookupQuery–thiswillensurethatboththeLookupConfigandtheLookupQuery
endupintheexportfile.
DynamiclookupQueries
MatchingforastandardLookupQueryisdonebyspecifyingtheexactAPInameofafieldontheobject
intheLookupQuerysyntax.However,theremaybesomesituationswherethenameofthefieldthatyou
wouldliketomatchissetduringtheconfiguration ofaproductbyaSalesUser.Incaseofanattribute,a
referenceisneededtomatchthefieldwithdatageneratedbyaSalesUser.Thisisaspecialcasewhere
theattributereferencedoesnotusecurlybracesbut,rather,itusesnormalbraces().
AnextrastepisneededwhencreatingadynamicLookupQuery.Thisinvolvesappendingthesuffix’__c’
totheendoftheattributereferenceinanintermediary attribute.
Theonlypurposeofthisintermediary attributeistocreatetheAPInameofthefieldthatwewouldliketo
query.Therefore,itcanbehidden.ThisAttributeshouldbeoftypeCalculationandtheformulausedinthe
defaultvaluefieldshouldbe:
{Name of Attribute} & '__c'
ThesyntaxformulathatshouldthenbeusedfortheLookupQuerywillbe:
{$Lookup(Name of Lookup Query):(Name of Intermediary Attribute)}
NOTE:AlthoughthereisnovalidationontheLookupQueryName,Configurator references
lookupqueriesbyname.Itisnecessarytoensureitsuniqueness acrosstheorg.Thiswillensure
appropriate recordretrievalwithDynamicLookups.
Customised Lookups
TheCustomised LookupisafeatureoftheConfigurator thatallowsUserstowriteandimplementacustom
Apexclassthatwillreturnrowsforthelookupscreenandvaluesfordynamiclookups.Thisgivesthe
implementor fullcontroloverwhichrecordswillbedisplayed,basedonthelogicimplemented intheApex
class.
Thecustomclasswilldeterminethesetofrecord(s)thatwillbereturnedforaselection(orasaresult)in
theUserinterface.Itmustextendthecscfga.ALookupSearch virtualclassanditsmethods:
•Object[] doDynamicLookupsearch(Map<String, String> searchFields, String productDefi-
nitionID)
–Returnsalistofobjectstobeusedindynamiclookups(onlythevalueofthefirstobjectinthe
listisusedifthelisthasmorethanonerecord).
•StringgetRequiredAttributes()
–Returnsanarrayofattributenamesrequiredasinputparameters forthesearch,represented as
aJSONarrayandencodedinaString.
•Object[] doLookupSearch(Map<String, String> searchFields, String productDefinitionId,
Id[] excludeIds, Integer pageOffset, Integer pageLimit)
–ReturnsanarrayofobjectsthatwillbedisplayedintheLookupAttributepop-outwindow.
Touseyourclasstoreturnalistofrecordswiththeirfieldvalues,theclassnamemustbesetasavalueof
Customised Lookup(Lookupcustomisations implementation field)propertyoftheLookupConfig.
NOTE:
•ListandSearchColumnsarestillrequiredontheLookupConfigscreen(ObjectMapping
section).
•TheLookupQuerystillneedstobeassociatedwiththeLookupConfig,inorderforthe
dynamiclookupstobeabletoreferencethefield.
•LookupCriteriaisnotrequiredandwillnotbeusedtofurtherfiltertheresultsreturnedby
theclassthatimplemented cscfga.ALookupSearch. Therefore,afilteraddedonLookup
ConfigwillbeignoredifCustomised Lookupisused.
•WhenexportingProductModelsintoaJSONfile,valuesfromLookupcustomisations im-
plementation fieldwillbeexportedtoo.Makesureyourcustomclassesexistonthedes-
tinationenvironment beforetheimportoftheProductModel.
•DynamicLookupswithaCustomclassaresupportedontheUXenginebutonlyifthe
Referenced AttributesfieldontheLookupQueryrecordismanuallypopulatedwiththe
namesofattributeslistedingetRequiredAttributes,
•Itistheresponsibility oftheimplementer ofthecustomclasstoprovideanaccuratelistof
referencedattributesforthelookupSOQLquerytobeexecuted.
ExampleCustomised Lookup
global class AccountLookupCustom extends cscfga.ALookupSearch {
public override String getRequiredAttributes() {
return '[]';
}
public override Object[] doLookupSearch(
Map<String, String> searchFields,
String productDefinitionId,
Id[] excludeIds,
Integer pageOffset,
Integer pageLimit
) {
// Support for paging
final Integer SELECT_LIST_LOOKUP_PAGE_SIZE = 25;
final Integer SELECT_LIST_LOOKUP_PAGE_SIZE_LIMIT = 26;
Integer recordOffset = pageOffset * SELECT_LIST_LOOKUP_PAGE_SIZE;
// To support MultiSelect Lookup please add condition to
// exclude list of Ids provided in excludeIds parameter
// Example: AND (id not in :excludeIds)
String searchValue = ApexPages.currentPage().getParameters()
.get('searchValue');
String searchQuery;
if (searchValue == null) {
searchQuery = 'SELECT id, website, industry, name, type'
+ 'FROM Account '
// for Multi Select Lookups it is important to
// exclude Ids of records that are already selected
+ 'AND (id not in :excludeIds) '
+ 'ORDER BY name ASC '
+ 'LIMIT :SELECT_LIST_LOOKUP_PAGE_SIZE_LIMIT '
+ 'OFFSET :recordOffset';
} else {
String likeValue = '%' + searchValue + '%';
searchQuery = 'SELECT id, website, industry, name, type '
+ 'FROM Account '
+ 'WHERE (Name LIKE :likeValue OR Industry = :searchValue)'
// for Multi Select Lookups it is important to exclude Ids
// of records that are already selected
+ 'AND (id not in :excludeIds) '
+ 'ORDER BY name ASC '
+ 'LIMIT :SELECT_LIST_LOOKUP_PAGE_SIZE_LIMIT '
+ 'OFFSET :recordOffset';
}
List<Account> accs = Database.query(searchQuery);
return accs;
}
}
Intheexampleabove,aclassnamedAccountLookupCustom implements cscfga.ALookupSearch inorder
toprovidefunctionality forastandardlookupattribute.Therearenoattributesthatneedtobereferenced,
sogetRequiredAttributes returnsnoattributes.Sincetheclasswon’tbeusedbydynamiclookups,the
doDynamicLookupSearch methodisomitted.
doLookupSearch methodmustreturnalistofobjectsthatwillbedisplayedonthepop-outwindowofthe
LookupAttribute.Itisuptothecreatoroftheclasstodeterminewhatobjectswillbereturned,inwhat
orderandfromwhere(itispossibletouseexternaldatasources).Theimplementer needstofetchallof
thefieldsthatarelistedinthelistandsearchtheobjectmappingsonLookupConfigthatimplementthis
Customised lookupclass.Incasethatimplementations needtolimitwhichfieldswillbevisibleonUser
Display,pleaseusetheListColumnsmapasitwasintended.
Intheexampleabove,pagingisimplemented toallowforqueriesthatreturnmorethan25results(thelimit
ofrecordsshownonasinglescreen).Withoutit,onlythefirst25recordswouldbeavailableforselection
ontheLookuppop-outwindow.ThepagesizeMUSTbesetto25recordsandaquerylimitedto26.The
26threcordisindicatorthatthereismoredataafterthecurrentpage:
final Integer SELECT_LIST_LOOKUP_PAGE_SIZE = 25;
final Integer SELECT_LIST_LOOKUP_PAGE_SIZE_LIMIT = 26;
TheSearchvalueisreceivedfromtheLookupattributeviapop-outpageparameters. Thesearchcanbe
runagainstaliteralvalue,oragainstvaluescontainingthesearchterm:
String searchValue = ApexPages.currentPage().getParameters().get('searchValue');
String likeValue = '%' + searchValue + '%';
Multiplecolumnscanbequeriedagainstthesearchvalue,butpleasemakesureUsersknowwhatbehaviour
toexpect.Intheexampleabove,theycansearchforapartoftheAccount’sname,orforitsexactindustry
(e.g.Banking):
WHERE (Name like :likeValue OR Industry = :searchValue)
ExampleCustomised SelectListLookup
global class SLLAccountLookup extends cscfga.ALookupSearch {
public override String getRequiredAttributes() {
return '["Account industry"]';
}
public override Object[] doLookupSearch(
Map<String, String> searchFields,
String productDefinitionId,
Id[] excludeIds,
Integer pageOffset,
Integer pageLimit
) {
// Support for paging
final Integer SELECT_LIST_LOOKUP_PAGE_SIZE = 25;
final Integer SELECT_LIST_LOOKUP_PAGE_SIZE_LIMIT = 26;
Integer recordOffset = pageOffset * SELECT_LIST_LOOKUP_PAGE_SIZE;
String searchValue = '%' + searchFields.get('searchValue') + '%';
String industrySearch = searchFields.get('Account industry');
String likeIndustry = (
(industrySearch == null)
? '%'
: '%' + industrySearch + '%'
);
List<Account> accs = [
select Id, Website, Industry, Name, Type
from Account
where Name like :searchValue
and Industry like :likeIndustry
order by Name asc
limit :SELECT_LIST_LOOKUP_PAGE_SIZE_LIMIT
offset :recordOffset
];
return accs;
}
}
TheclassSLLAccountLookup isusedtocustomizeaSelectListLookupattribute.Ittoodoesnotrequirethe
doDynamicLookupSearch method.Toallowfilteringofresults,theattributeAccountindustryisreturnedby
getRequiredAttributes .
doLookupSearch methodimplements pagingtoallowforinfinitescrollintheUXEngine.Withoutit,the
completerecordsetwouldbeloadedinSelectListLookup.
NOTE:Thestandardenginewillalwaysdisplayamaximumof25resultsinSelectListLookup
andwon’tdisplaycolumnnames.
TheSearchvalueisreceivedfromSelectListLookupsviathesearchFields mapusingthesearchValue key.
Thisimplementation usesthesearchvaluetoquerythenameoftheaccount,andreferencedattributeto
limittheindustryoftheaccount:
String industrySearch = searchFields.get('Account industry');
String likeIndustry = (
(industrySearch == null)
? '%'
: '%' + industrySearch + '%'
);
ExampleCustomised DynamicLookup
global class DynamicAccountLookup extends cscfga.ALookupSearch {
public override Object[] doDynamicLookupSearch(
Map<String, String> searchFields,
String productDefinitionID
) {
List<Account> accs = [
select Id, Website, Industry, Name, Type
from Account
where Id = :searchFields.get('A Custom Account ID')
];
return accs ;
}
public override String getRequiredAttributes() {
return '[ "A Custom Account ID" ]';
}
}
TheDynamicAccountLookup classcustomizes Dynamiclookupqueries.Assuchitdoesnotneedtoim-
plementdoLookupSearch ,andgetRequiredAttributes onceagainreturnsanattributewhichwillberef-
erenced.
ThedoDynamicLookupSearch methodmustreturnalistofObjectsthatwillbeusedforDynamicLookups.
Bydefault,onlythefirstobjectisusedonthescreen,incasemorethanoneobjectisreturned.Itisforthe
creatoroftheclasstodeterminewhatobjectswillbereturned,inwhatorderandfromwhere(itispossible
touseexternaldatasources).
Intheexampleabove,thevalueoftheattributeACustomAccountIdisusedtofetchthedesiredrecord:
where id=:searchFields .get('A Custom Account ID' )
Notesfortheimplementer:
•Thesearchincustomised lookups(pop-upwindowsorselectlistsearch)willnotworkunlesstheim-
plementeruses:ApexPages.currentPage().getParameters().get('searchValue') inacustom
classtocheckforvaluesoffieldsthatmatchtheinputtedvalue.
•IdandNamefieldsneedtobequeriedeverytimeindoLookupSearch ,whetheryouusethemornot.
Thesefieldsareautomatically filledonthepop-upwindowandareneededtodisplaydata(records).
•Avoidloopsatalltimes!Itissafertoseparateseveraldynamiclookupsonseveralqueries(andconfigs)
thantoaccidentally makealoopinreferencedattributes.
•OneLookupConfigthatimplements Lookupcustomisation willalways(andoneachqueryithas)
returndatafromthecustomclassused.
•Pagingneedstobeimplemented inthecustomclasstoallowfordisplayofmorethan25results.
•PleaseuseandimplementoperatorsaccordingtoApexspecifications (bothincodeandinSOQLs).
•OntheinstalledConfigurator packages,donotforgettouseprefixes(cscfga__ or cscfga. ).Use
cscfga__whenreferencing objectsandfieldsandusecscfga.whenreferencing Apexclasses.
•PleasemakesurethatonlyattributesreferencedinSearchmethodsareincludedinthelist.There-
sultSearchmethodsreturniscachedandusedeverytimeitisrequired,iftherewerenochangesin
requiredattributes.Includingunnecessary attributescouldcausetheapplication torunthesearch
again,withoutgettingdifferentresults,hinderingtheUser’sexperience incaseofmorecomplex
queries.
DynamicLookupCaching
Previously,theonlycachingofdynamiclookupqueryresponseswasdoneduringtheconfiguration edit
session,whereeachdynamiclookupresponsewouldbecachedinmemoryuntiltheConfiguration was
persisted,ortheeditsessionwascancelled.Asasideeffect,thiscausedtheloadingtimesoftheedit
modetobelonger,themoredynamiclookupswerepresentinthemodel,aseachdynamiclookupwould
loaditsinitialdatafromtheserver.Longer-term cachingofdynamiclookupresponseswillretrievethedata
fromtheserverandcacheitlocallybetweeneditingsessions.
ToenabledynamiclookupcachingforaspecificLookupQueryobject,it’snecessarytocreateacaching
configuration forit.Thiscanbedonein2ways:
•ThroughtheLookupQueryeditpage
•ByusingtheediticonontheBulkcachewarm-updatageneratorpagethatcanbeaccessedfrom
thelookupquerylistview
Thecacheconfiguration consistsofthefollowing3values:
•Time-to-Live (inminutes).Thisvaluedefines,inminutes,howlongthevaluewillbekeptinthecache.
•AbsoluteExpiration.Withthisvalue,itispossibletodefineuntilwhatdatethevaluewillbekeptin
cache.
•CacheWarming.Consistsof2methods:
–lazy-cachesthedatainthelocalbrowsercache
–eager-cachesthedatainanattachment ontheserverside,whichisthendownloaded tothe
localstorageBothmethodscachethedatalocally.
Theformatisasfollows:
{"ttl":0,"expiresOn":0,"cacheWarming":"eager"}
Time-to-live (ttl)isinminutes.Expiresonisstoredwiththeepochtimestamp.
NOTE:Whenaqueryiscachedandtherehasbeenachangeinthedataitretrieves,itwill
notchangeitsstatusfromCurrenttoUpdatable,regardlessofthetime-to-live andexpiration.
EagercacheswillremaininCurrentregardlessoftheexpiration,aslongasthedatahasnot
changed.
Addingcachingconfiguration viatheLookupQueryEditpagefor:
Classic:
Lightning:
Addingcachingconfiguration viaaVisualforce pagefor:
Classic:
Lightning:
NOTE:IfthebuttonisnotvisibleontheLookupQuerylist,itcanbeaddedbynavigatingto
Setup>Objects>LookupQuery>SearchLayouts>Listview.
Afterselectingacoupleofquerieswiththecheckboxes andclicking“GenerateCacheWarmupData”,the
UserisredirectedtotheVisualforce page.
Clickingtheediticonopensanewwindow
NewAPIforcacheinvalidation andgeneration
TheDynamicLookupQueryCachingfunctionality hasbeenextendedwithanAPItoinvalidateandgenerate
cachewarmupdata.BothmethodsarepartoftheLookupCacheManager class.
•global static Id generateCacheWarmupData(Id lookupQueryId)
–Generatesthecachewarm-updataattachment fortheLookupQuerywiththeprovidedSFDC
ID.
•global static void invalidateCaches(List<Id> lookupQueryIds)
–Invalidatesthecachebymodifyingthecachingconfigurations oftheLookupQuerieswiththe
providedSFDCID.Cachingconfiguration’s expirationtimestampissettocurrenttimestamp,
causingdownstream caches(e.g.inthebrowser)tobecleared.
LightningConnectObjectSupport
LightningConnectallowsSalesforceUserstointegrateexternaldatasources,liketheirowndatabases,
asregularSalesforceobjects.ThissupportisnowextendedintotheConfigurator, allowingUserstouse
LightningConnectobjectsforLookuptypeattributesanddynamiclookups.
ExternalObjectscanberecognized bythedistinctive __xsuffixinSalesforce. Searchinginlookuptype
attributesonlymatchesfromthestartofthefieldvalueandiscase-sensitive. Fulltextsearchandcase
insensitivity iscurrentlynotsupportedinlookupsagainstexternalobjectsduetoSalesforcelimitations.
ForLookupattributes,Lightningconnectobjectscanonlybeusediftheyhaveasimplekey.Objects—
compositekeysarenotsupported.
NOTE:Todisplayvaluesforlookupsduringconfiguration, theCSVfieldonthelookupattribute
mustbeset.
2.7CascadeDeleteofProductMetadata
ThismeansthatthedeletionofProductDefinitionwilldeleteassociatedAttributeDefinitions, Actions,Rules
andPredicates.
ThissectiondescribeshowCascadeDeleteofProductMetadatawillwork.
Generalrules:
•IfaProductDefinitionwasusedforaProductConfiguration, thenitcannotbedeleted
•IfanAttributeDefinitionwasusedforanAttribute,thenitcannotbedeleted
•IfanAttributeFieldDefinitionwasusedforAttributeField,thenitcannotbedeleted
IfaProductDefinitionisbeingdeleted,thefollowingwillbedeletedaswell:
•Object(ObjectMapping)anditsFieldMappings,ifassociatedonlytotheProductDefinitionbeing
Deleted
•allofitsAttributeDefinitions
•allofitsAttributeFieldDefinitions
•allofitsRulesassociatedwiththeProductDefinitionbeingdeleted
•allofitsPredicatesassociatedwithrulesandassociatedwiththeAttributeDefinitionsthatarebeing
deleted
•allofitsActionsassociatedwiththeProductDefinitionbeingdeleted
•allofitsActionsassociatedwiththeAttributeDefinitions, belongingtotheProductDefinitionbeing
deleted
•ActionsassociatedwiththeRule,butnotnecessarily relatedtotheProductDefinitionbeingdeleted
(dirtyassociation)
•PredicatesassociatedwiththeRule,butnotnecessarilyrelatedtotheProductDefinitionbeingdeleted
(dirtyassociation)
•allofthedirectlyassociatedConfiguration ScreensandtheirSections
•allofthedirectlyassociatedScreenFlowsandConfiguration ScreensandtheirSectionsbelongingto
thoseScreenFlow
•ProfilePermissions
•SelectOptionsforRadioButtonsandSelectLists
•AvailableProductOptionassociations (butnotrelatedProductDefinitionsthemselves)
IfaProductDefinitionisbeingdeleted,thefollowingwillnotbedeleted:
•Associated DateRanges
•Associated EligibilityrulesandCriteria
•Associated LookupConfigs,theirQueries,theirCriteria,associatedObjectMappingsandtheirField
Mappings
•SharedObjectMappingsandtheirFieldMappings
NOTE:Beforedeletinganydefinitiondata,itisrecommended toruntheLinttooltodetectall
incorrectdatarelationships. Thiswillhelpavoidunexpected deletioncascades.
NOTE:
•IfaProductCategorysharesaProfilePermission withaProductDefinitionbeingdeleted,
theProfilePermission willnotbedeleted
•IfaScreenflow isbeingusedbytwoProductDefinitions, andassociateddirectlywithboth
definitions(viaScreenFlow forthisproductassociation), thentheScreenflow willnotbe
deleted.However,anyConfiguration ScreensofthatScreenflow, directlyassociatedwith
theDefinitionbeingdeleted(viaConfigScreenAuto-Generated Configuration Screens),
willbedeleted.Screenflows shouldnotbesharedbetweenmultipleProductDefinitions.
•IfaScreenflow isbeingusedbytwoProductDefinitions, butisassociateddirectlyonlyto
theonenotbeingdeleted(viaScreenflow forthisproductassociation), thentheScreenflow
willnotbedeleted.However,anyConfiguration ScreensofthatScreenflow, directlyasso-
ciatedwiththeDefinitionbeingdeleted(viaConfigScreenAuto-Generated Configuration
Screens),willbedeleted.
•Iftheonlyassociation betweentheProductDefinitionbeingdeletedandaScreenflow is
aPredicate,theScreenflow willbedeleted.
3OtherfeaturesofConfigurator
3.1Pricing
Configurator providesarangeoftoolsforimplementing thepricingofproductsandassociatedentities
modelledinorassociatedwithConfigurator.
Thissectionwillbrieflyintroducepricingcapabilities availableinConfigurator.
TherearefourwaystosetapriceusingConfigurator:
•Attributebasedpricing
•Rulebasedpricing
•LookupQuerybasedpricing
•Charges(refertotheChargessection)
Astrategicdecisionmustbeundertaken todecidewhichpricingstrategyisbestsuited.
3.1.1Attributebasedpricing
Abasepriceisaliteralpricethatisentereddirectlyintotheproductmodel.Basepricesareusuallyused
wherepricesdonotdependonvariableordercapturetimefactorsandarerelativelystatic.
Attributescanholdpricesinthreeways:
•BasePrice
•SelectOptionPrice
•CalculatedPrice
Baseprice
ABasePriceshouldbedefinediftheAttributeisrequiredtoholdastaticvaluethroughout, overridingany
otherattributevalueoroptionsselectedduringtheproductconfiguration process.
Consideralternatives insituationswhereitisrequiredtoshareapriceacrossmultipleproducts,orwhere
thepriceneedstobeupdatedfrequently.
NOTE:TheAttributeDefinition’s BasePriceiscopiedintotheAttribute’sPriceonlywhenanew
Configuration isbeingcreated.
NOTE:TheBasePricevaluewillbeoverriddenbytheSetPriceactiontargetingthesameAt-
tribute.Formoreinformation onRulebasedpricing,seesectionRulebasedpricing
Selectoptionprice
AnotherwayofdefiningpricesonAttributesisdefiningthemforspecificSelectOptions.Thisisstillbase
pricingsinceitisaliteralprice(notcalculated).
ThepriceoftheAttributecanbecontrolledthroughAttributebasedpricing.However,thismethodof
pricingdoesnotallowformorecomplexpricingstructureswherepricesarebaseduponthedependencies
betweenAttributes.
Whenselectinganoptionthathasadefinedprice,theselectlistsortheradiobuttonspricewillbeupdated
withthatprice.Whenclearingtheselectlistorradiobuttonorselectinganoptionwithnopricedefined,
theAttribute’spricewillnotbechanged,leavingittotherulestomanageit.
Calculatedprice
Arithmeticexpressions canbeusedtocalculatepricesduringProductConfiguration. Itisverytypicalto
usesuchexpressions tocalculateanactualpricebasedonanumberofpricefactors,forexample,Price
Formulae.PriceFormulaecanuseacombination ofmultiplefactors,weightings, discountsandsoonto
calculateasinglefinalprice,forexample:
(((Bandwidth Charge + Port Charge) x Boost Allowance Factor) – Discount) / Contract Length in Months
Expressions canbesetoncalculationattributes,whereastheexampleabovewouldbeplacedintheDefault
Valuefield,ortheycanbecombinedwithRules.Rulebasedpricingwillbebrieflyexplainedinthefollowing
section.
3.1.2Rulebasedpricing
Rulebasedpricinggivesmoreflexibilitytomodelacomplexpricingstructurethatincludesverycomplex
dependencies betweenattributes.UsingRulebasedpricingallowsausertospecifythePriceofavery
specificconfiguration throughtheuseofPredicatelogicandtheSetPriceAction.
IfPricingisbaseduponatable,theneachcellinthetableshouldhaveadifferentrule.Thisallowsthe
Usertoexertcontrolovereachspecificconfiguration ofaProducttoensurethatPricesareastheyshould
be.However,thismethodofPricingisnotidealforextremelylargeconfigurations wheretherewouldbea
largernumberofPricingRules.
Formoreinformation onRules,seethesectionRules,PredicatesandActions.
3.1.3Lookupquerybasedpricing
TheidealPricingstructureforlargeconfigurations wouldprobablybeLookupQuerybasedpricing.Itallows
theuserthesamedegreeofcontrolasrule-basedpricing,withouthavingtocreatetherulestructure.
Thebaselineforlookupquerybasedpricingisthepricingmatrix–anobjectthatholdsinfoaboutprod-
ucts/services thatcanbesoldwithassociatedprices.
Thepricingobjectshouldbemaintained usingtheDataLoadertomaintaindataintegrity.
However,duetotheeffortrequiredformaintaining thepricingobject,thisshouldonlybeusedforlarge
configurations whereitwouldtakelongertocreateandmaintainpricingRules.
Designingapricingtable
Thebaselineforlookupquery-based pricingisthepricingmatrix–anobjectthatholdsinfoaboutprod-
ucts/services thatcanbesoldwithassociatedprices.
ItisthereforeimportantthatyourPricingObjecthasthecorrectstructure.Thecorrectstructureapplies
mainlytofieldtypesandtheircontent.Forexample,afieldthatwillbeshownforstoringpricevalues
shouldbeoftypeCurrency.Ifanotherfieldshouldshownumericvalues,thenitshouldbedefinedas
Number.IfthatsamefieldshouldstoreonlyIntegertypenumbers,thenitsdefinitionshouldbeNumber
(18,0),andnotNumber(16,2).Similartothat,thecontentofthatfieldshouldmatchitsdatatype.
Thedatatypeofthefieldinthepricingtable(oranyotherobjectwhichisusedforDynamiclookups)should
matchtheAttributeDataTypethatusesDynamiclookup,asexplainedintheLookupsection.
ASamplePricingTableisshownbelow:
City LineSpeedMonthlyRecurringCharge
London 10Mbps 750
London 25Mbps 1500
Manchester 10Mbps 900
Manchester 25Mbps 1800
FromthisPricingTable,wewouldliketobeabletoreferencetheMonthlyRecurringRevenuefieldon
theobjectwhentheMonthlyRecurringRevenueisdetermined dynamically byboththeCityandtheLine
Speed.
Ascanbeseenintheexampleabove,eachofthepriceaffectingfactorsisacolumninthepricingtable.A
LookupQuerywithLookupCriteriamatchingtheCityandLineSpeedfieldswill‘find’therecordandthe
MonthlyRecurringRevenuecanthenbefound.
LargerPricingTablesfollowthissamebasicstructure.Ageneralruleofthumbisthatallprice-affecting
factorsshouldbecolumnsinthePricingTableandfieldsonthePricingobject.ThisallowsaUserto‘trim’
thetablebasedonthedatacollectedbyaSalesUser.
UsingdynamicLookupQueriesallowsaUsertoreducethesizeofaPricingTableandhencereducethe
sizeoftheobjectthatwillbemaintained inSalesforce. Theoptionsforoneprice-affecting factorcanbe
specifiedascolumnsinthetabletodynamically referencethefieldonaspecificrecord.Usingtheabove
examplePricingTable,toenabledynamicLookupQueries.
ThePricingTablewouldappearinaspreadsheet as:
City 10Mbps25Mbps
London 7501500
Manchester 9001800
3.2ModelDiscounts
3.2.1DataModel-Attribute
Fieldsimportanttothemodeldiscountare:
Name APIName Description
ListPrice cscfga__list_price_-
_cListPricecontainsthepricebeforethediscountis
applied.
DiscountType cscfga__discount_-
type__cDiscounttypethatwillbeappliedtosalesprice.
Couldbeanabsoluteorrelativevalue.
DiscountAmount cscfga__discount_-
amount__cValueofdiscount.Formulafield.Depending on
theDiscountTypefieldthisfielddisplaysthe
absoluteorrelativevalueofadiscount.
DiscountType
Tosupportdiscounting, anadditionalfieldisaddedthatdefinestheDiscountTypethatcanbeused.Two
discounttypevaluesarevalid:“amount”(absolute)or“percentage” (relative).
Ifnoneofthevaluesareset,thedefaultvalue“amount”isused.
DiscountAmount
DiscountAmountrepresentsthedifferencebetweentheListPriceandSalesPriceofanAttributeLineItem.
TheformulaforcalculatingtheDiscountAmountisthefollowing:
IF (ISBLANK(Discount_Type__c), null,
IF (ISBLANK(Price__c) && ISBLANK(List_Price__c), null,
IF (ISBLANK(Price__c) || ISBLANK(List_Price__c), 0,
IF (Price__c == 0 && List_Price__c == 0), 0,
IF (Discount_Type__c == "percentage" && Price__c > 0 && List_Price__c == 0, null,
IF (Discount_Type__c == "amount", List_Price__c - Price__c,
(1 - Price__c / List_Price__c) * 100 ))))))
Calculations andscenarioscoveredwiththeformula:
#DiscountTypeListPriceSalesPrice
1amount null null
2amount null 0
3amount null 0
4amount null 100
5amount 100 null
6amount 0 0
7amount 0 100
8amount 100 0
9amount 100 50
10amount 50 100
11percentage null null
12percentage null 0
13percentage 0 null
14percentage null 100
15percentage 100 null
16percentage 0 0
17percentage 0 100
18percentage 100 0
19percentage 100 50
20percentage 50 100
Discountamountdisplay
Quantityaffectsthediscountamountdisplay.
Pleasenotetherearetwovariationsonamountsthataredisplayeddependingonthediscounttypeselected
–eithertheamount(absolute)orthepercentage (relative).
If“amount”isselectedastheDiscountTypefortheAttributeLineItem,havingalargequantityofunits
affectsthetotaldiscountfortheitem.Inexample1,theunitmayhaveaDiscountAmountof€100and2
unitsmayhaveaDiscountAmountof€200.
If“percentage” isselectedastheDiscountTypefortheAttributeLineItem,thenthediscountamountstays
identicalnomatterhowmanyunitsarebeingspecified.Inexample1,aunitmayhaveaDiscountAmount
of10%,andwhen2ormoreunitsareselected,theDiscountAmountstays10%.Anexampleforbothcan
beseeninthefollowingimage.
PleasenotethatnullvaluesarenotdisplayedintheUI(BasketSummaryPage).
So,ifoneofthefollowingfieldsisnull:
•ListPrice
•Discount(DiscountAmount)
•SalesPrice
ItwillnotbedisplayedintheUI.
ForreferenceonwhentheDiscountAmounthasanullvalue,pleaseconsultthetableabove.
Actions
Therecommended waytomanipulatethefieldsListPrice(list_price__c )andDiscountType(discount_-
type__c)onanAttributeobjectisthroughtwoactions:
•SetListPriceAction
–Byusingthisaction,theListPriceattributefieldcanbeset
–TheRecordTypeusedforthisactionis“SetListPrice”
•SetDiscountTypeAction
–Byusingthisaction,itispossibletosettheDiscountTypeattributefield
–TheRecordTypeusedforthisactionis“SetDiscountType”
–TwopossiblevaluesarevalidforthesetDiscountType action:amountandpercentage.
–Ifnotsetwithaction–default,thevaluefortheDiscountTypefieldwillbe“amount”
NOTE:TherearenovalidationsandsyncbetweenthevalueofListPriceandSalesPrice.It
istheresponsibility oftheProductDesignertoensurethattheSalesPriceandListPriceare
correctlyset.
3.2.2BasketSummaryPage
WhenenabledwiththeCustomSetting“ShowListPriceandDiscountAmount”,itwillshowadditional
columns.
AttributeLineItems
PriceisusedastheSalesPrice;ListPriceisusedastheListPrice.
Opportunity LineItems
TheOpportunity LineItemListPriceispopulatedwiththevaluefromtheProductConfiguration LineItem
ListPrice.
QuoteLineItems
QuoteLineItemListPriceispopulatedwiththevaluefromtheProductConfiguration LineItemListPrice.
3.3ProductLevelDiscount
Discountsareappliedduringthecalculationoftotalcharges,aftertheConfiguration’s ruleshavebeen
executedandline-itemdiscountshavebeencalculated.It’spossibletosetmultiplediscountsonaone-off
orrecurringcharge.
3.3.1Implementation
Theimplementation consistsofseveralbroadareas:
•Addingnewfields,perdesign,andimplementing theircalculationlogic
•Supportfordiscount-bearing lineitemAttributes
•Discountcalculationengine
•Basketpagepresentation
3.3.2Pricing-relatedfields
ThefullsetofadditionalfieldsforProductConfiguration isasfollows.Theactualdiscountsappliedtothe
productarestoredinadatastructurewithintheDiscountsfield.
Name Type Description
ParentDiscount Picklist Either‘inherit’or‘replace’.If‘inherit’,this
configuration willautomatically applyitsparent
product’sdiscount,ifany,toitself(andtherefore
therecannotbeadiscountspecifictothis
configuration). Onlyappliestopercentage
discountsontheparent.If‘replace’,theparent’s
discountisignoredandanyspecifiedinthe
‘Discounts’fieldareapplied.
Name Type Description
Discounts LongText Asystem-controlled fieldcontainingJSONdata
representing thediscountsforthisproduct.A
sampleJSONstructureisgivenbelowfor
reference(thismaychangeandisgivenasan
illustration).
One-OffCharge Roll-Up
SummaryThefinalownone-offchargeofthisproduct.
Calculatedbysummingthesalespricesofthe
product’sownone-offlineitemsandapplyingthe
product-level one-offdiscount.
RecurringCharge Roll-Up
SummaryThefinalownrecurringchargeofthisproduct.
Calculatedbysummingthesalespricesofthe
product’sownrecurringlineitemsandapplying
theproduct-level recurringdiscount.
One-OffChargeProduct
DiscountValueCurrency Theabsoluteproduct-level discountvalueonthe
one-offcharge.
RecurringChargeProduct
DiscountValueCurrency Theabsoluteproduct-level discountvalueonthe
recurringcharge.
One-OffChargeLineDiscount
ValueCurrency Theabsolutevalueofaproduct’sownone-offline
itemdiscounts.Thisdoesnotapplyforattribute
leveldiscounts.
RecurringChargeLineDiscount
ValueCurrency Theabsolutevalueofaproduct’sownrecurring
lineitemdiscounts.Thisdoesnotapplyfor
attributeleveldiscounts.
UnitOne-OffCharge Currency TheOne-OffChargeofthisconfiguration withthe
One-OffChargeDiscountapplied,plustheChild
Products’TotalOne-OffCharge,forasingleunit
oftheproduct.
UnitRecurringCharge Currency TheRecurringChargeofthisconfiguration with
theRecurringChargeDiscountapplied,plusthe
ChildProducts’TotalRecurringCharge,fora
singleunitoftheproduct.
TotalOne-OffCharge Currency TheUnitOne-OffChargemultipliedbythe
quantity.
TotalRecurringCharge Currency TheUnitRecurringChargemultipliedbythe
quantity.
ContractTerm Number ContractTermforthisProductConfiguration. It
canbederivedfromProduct’sContractTermor
withSetContractTermactionduring
configuration process.Itisanumberwhich
combinedwithContractTermPeriodvalue
definesthecontract-binding period.
ContractTermPeriod Number ThemeasureoftimeusedalongwithContract
Termtodefinethecontract-binding period.
Expressedasthenumberoftimestheperiod
occursinayear,forexample:Annually(1),
Quarterly(4),Monthly(12),Fortnightly(26)and
soon.
Name Type Description
LineItemRecurrence Frequency Number Recurrence FrequencyforRecurringProductsof
theProductConfiguration. Itcanbederivedfrom
Product’sDefaultRecurrence Frequencyorwith
theSetRecurrence FrequencyActionduringthe
configuration process.
LineItemBillingFrequency Number BillingFrequencyforRecurringProductsinthe
ProductConfiguration. Itcanbederivedfrom
Product’sDefaultBillingFrequencyorwiththeSet
BillingFrequencyactionduringtheconfiguration
process.
Someofthesefieldswillnotbeavailableonthelayoutpagepostinstallationandwillneedtobeadded.
NOTE:Alldescendant ProductConfigurations (Children,Grandchildren …)willinherittheLine
ItemRecurrence Frequency, ContractTermandContractTermPeriodfromtheroot(Parent)
ProductConfiguration. KeepthisinmindasitisreflectedontheBasketDetailPage(alldescen-
dantProductConfigurations usetherootLineItemRecurrence Frequency,ContractTermand
ContractTermPeriodvaluesforcalculation) intheformoftheamounts(TotalPriceandTotal
ContractValue)beingcharged.
Thefollowingcalculationdiagramsclarifytherelationship betweenthefieldsintheabovetable.First,a
simplecaseofaconfiguration withnorelatedconfigurations:
Whenrelatedconfigurations arepresent:
3.3.3Discount-bearinglineitems
TheexistingfieldsOne-offchargeandRecurringchargearedefinedasroll-upsummaries onlineitem
attributes. Thisdefinitioncan’tbechangedoncepackaged. Bythedefinitioninthedesigndocument,
thesefieldsshouldincludeproduct-level discounts.Toachievethis,theimplementation callsforlineitem
Attributesthatwillcarrytheproductleveldiscount.
Theproductdiscountbearingattributesmusthavetheseproperties:
•Nodefinition
•NotloadedintomemoryaspartoftheProductConfiguration, astheyarenotapartoftheconfigura-
tion.
•AConfiguration thathasaproduct-level discountwillhaveatmostoneone-offandatmostone
recurringattributeforthispurpose.AConfiguration thatdoesnothaveaproduct-level discountor
theamountofthediscountis0willnothavethecorresponding attribute.Aconfiguration withonlya
recurringdiscountbutnoone-offdiscountwillhaveoneattributefortherecurringdiscount,andno
attributefortheone-offdiscount.
•TheIslineitemcheckboxisalwaysticked.TheIsrecurringcheckboxistickediftheattributecarries
therecurringdiscount.
•Theseattributeswillbemanagedbythediscountcalculationengine,whichisinvokedwhenever
configuration pricesarerecalculated andproduct-level discountsneedtobeapplied.
3.3.4Basketpagediscountpresentation
ProductLevelDiscountsarepresentedinasimilarwayaslineitems.Theyareseparatedfromactualline
items.Eachdiscountwithoutatimelimitispresentedinthediscountcolumnasapercentage andinthe
Salespricecolumnasanegativeabsoluteamount.
Incasethereare2discountelementsnexttoeachotherwiththesamesourceanddescription, oneforthe
one-offandonefortherecurringcharge(withnoterm),theyshouldbepresentedasoneline.
TimelimiteddiscountsareonlypresentedintheTCVcolumn(ifpresentonthelayout).
Toadd/editthemanualdiscountontheconfiguration, thefollowingiconintheactionscolumnwillbeused:
Aclickonthisiconwillopenadialoguepromptingforthefieldsneeded:Description, andtheAmountfor
boththeone-offandrecurringcharges.
Iftheamountistypedinwiththe%sign,itshouldsetthetypeto‘percentage’, otherwiseto‘absolute’.
3.3.5Supportoffsetinthediscountcalculation
Recurringdiscountsareappliedfromthefirstrecurrenceperiodonwards,dependingontheduration.A
recurringoffsetfieldallowsuserstosettheindexofthestartingrecurrenceperiodfromwhichthediscount
calculationwillbegin.Iftheoffsetfieldisanegativevalue,thediscountcalculation’s startingindexwillbe
countedfromthelastrecurrenceperiod.ThisfeatureiscurrentlyonlyavailableforProductLevelDiscounts.
3.3.6JSDiscountCalculator(API)
FunctionsareaddedwiththeCS.DiscountCalculator. ItispossibletocalculatediscountsfromJSusing
calculateDiscounts whichwillreturnapplieddiscountsandmodifychargesofthesentConfiguration. Itis
alsopossibletogetandsetmanualdiscountsusinggetManualDiscount orsetManualDiscount.
BothJSandApexsideswillofferthesameAPI.SomeofthefollowingAPIare:
•calculateDiscounts(Product _Configuration __ccfg):AppliedDiscount[]
–Recalculates thediscountsontheProductConfiguration. Itisexpectedthatalineitem/related
productsummation hasalreadybeenexecutedandthatthechargefieldscontainundiscounted
values.Thefinaldiscountedpricesarepopulatedintotheinputrecord.Returnsalistofcalculated
discountsastheyaretobeappliedontheConfiguration toreachthefinalprices.Eachelement
intheresultcorresponds tooneelementintheconfig’sDiscountsarray.
•setManualDiscount(Product _Configuration __ccfg,Stringcharge,Decimalamount,Stringtype,String
description, Integerterm):void
–Updatesthemanuallyspecifieddiscounttothespecifiedamountandtypeonthespecified
charge(eitheroneOfforrecurring).ThemethodwillsearchthroughtheDiscountsarrayonthe
config,lookingfortheonewherethesourceisspecifiedasManualontheappropriate charge.If
nosuchelementisfound,onewillbeaddedtotheendoftheDiscountsarrayandsetwiththe
specifiedvalues.Thevaluewillnotbepersisted-thatisbestlefttothecaller.
•getManualDiscount(Product _Configuration __ccfg,Stringcharge):Discount
–ReturnstheDiscountelementfromtheDiscountsfieldthathasthesourcesettoManualforthe
specifiedchargetype.Themethodreturnsnullifnomatchingelementhasbeenfound.
Preparingthedata
Topreparethedataforthediscountcalculatorwewillneedto:
1.ClonetheConfiguration (recommended, butoptional-thisdependsonwhatisneededsinceoneoff
andrecurringchargesaremodifiedontheConfiguration weprovidetothecalculatoraswellasany
changesdonetomanualdiscounts)
2.Addtheparseddiscounttotheclonedconfiguration objectThefollowingpieceofcodewilldojust
that:
var configReference = '';
var config = JSON.parse(JSON.stringify(CS.Service.config[configReference].config));
config['discounts__c'] = JSON.parse(CS.Service.additionalData.discountData[config.Id]);
NOTE:Inthiscode,itisnecessarytochangetheconfigReference tothereferenceoftheCon-
figurationtobeusedincalculations. ’’isareferencetotherootconfiguration.
Usingthecalculator
AfterthedataispreparedwehaveavariablenamedconfigwhichcontainsthedesiredConfiguration clone
withdiscountsstoredagainstit.
calculateDiscounts CS.DiscountCalculator.calculateDiscounts(config)
TheexpectedoutputwillbeanarrayofJSONobjectswiththefollowingformat:
{
"discountSource": "a0a5800000Aq10K",
"discountApplied": {
"discountCharge": "recurring",
"type": "absolute",
"amount": 3,
"description": "my discount description",
"duration": 2,
"source": "a0a5800000Aq10K"
},
"startingPrice": "10",
"discountedPrice": "7",
"discountAmount": "3"
}
TheorderofdiscountsispreservedfromtheDiscountsfieldfromtheProductConfiguration.
Inthisstructurewecanobserve:
•discountSource -IdoftheProductConfiguration fromwhichthediscountistaken(currentconfigu-
rationorancestor,ifitwasinherited)
•discountApplied -JSONofthediscountwhichwasapplied-sameasintheDiscountsfieldonthe
ProductConfiguration
•startingPrice -pricebeforethediscountisapplied
•discountedPrice -priceafterthediscountisapplied
•discountAmount –theabsolutevalueofthediscountwhichwasapplied(thevaluehereisalways
absolute,nomatterwhatthetypeoftheapplieddiscountwas)
getManualDiscount
CS.DiscountCalculator.getManualDiscount(config, ‘oneOff’)
Weexpectthemanualdiscounttobereturned.Dependingonthesecondparameterwhichcanbe‘oneOff’
or‘recurring’weexpectthemanualdiscountofthecorresponding typetobereturned.Again,theformat
isthesameasintheDiscountsfield.
setManualDiscount
CS.DiscountCalculator.setManualDiscount(config, ‘recurring’,10,‘percentage’, ‘mydescription’, 2)
Thisisexpectedtosetamanualdiscount.
•Secondparameter(‘recurring’) -discounttypethesameasingetManualDiscount.
•Thirdparameter(10)-amountofdiscount.
•Fourthparameter(‘percentage’) -typeofamount-‘percentage’ or‘absolute’
•Fifthparameter(‘mydescription’) -description ofthediscount
•Sixthparameter(2)-durationofthediscount(relevantfortimelimiteddiscounts).
NOTE:OnlyonemanualdiscountofatypecanexistatatimeonaConfiguration. Thismeans
thatifarecurringmanualdiscountisalreadysetonaconfiguration andtheuserattemptstoset
another,thenewdiscountwilloverwritetheoldone.Ifmorediscountsneedtobeaddedthe
sourceneedstobesettoanythingotherthanManual.
3.3.7ProductBasketsupportforcalculationofIntermediateDiscountResults
TheendpointforcalculatingIntermediate DiscountssupportsProductBaskets.Passedargumentsmustbe
eitheraSetofProductBasketorProductConfiguration Ids,orelseanexceptionwillbethrown.Example:
Set<Id> productBasketIds = new Set<Id> { 'a0b1t000005WvNz', 'a0b1t000005WtOd'};
Map<String, List<DiscountCalculator.IntermediateResult>> intermediateDiscounts
= cscfga.API_1.calculateIntermediateDiscounts(productBasketIds);
3.3.8SupportforparallelDiscounting
Inadditiontotheserialcalculationofdiscounts,Configurator supportsthecreationofadiscountgroup,
whichallowsparallelcalculation. Discountscalculatedinparallelallsharethesamestartingprice.The
discountstructureusedforparalleldiscounting usesversion3-0-0.Formoreinfoonthis,seetheVersioning
ofdiscountsfieldsection.
ApartfromtheadditionoftherequiredrecordType field,thebiggestdifferenceisgroupdiscountscon-
strainingtheuseofotherfields.Ifadiscountisagroupedone,onlythefollowingfieldswillbeavailable:
•recordType
•evaluationOrder
•memberDiscounts
•source
•description
•customData
Discountcreationexample
Thisisanexampleofaversion3-0-0singulardiscount:
{
"version" :"3-0-0",
"type":"percentage" ,
"source" :"API",
"recordType" :"single" ,
"discountPrice" :"sales",
"discountCharge" :"__PRODUCT__" ,
"description" :"10%",
"customData" :null,
"chargeType" :"oneOff" ,
"amount" :10
}
Ifwewantedtoexecutetheabovediscountalongwitha15%discountofthesameproperties,wewould
needtocreateagroupdiscount.
{
"version" :"3-0-0",
"source" :"Parallel" ,
"recordType" :"group",
"memberDiscounts" :[],
"evaluationOrder" :"parallel" ,
"description" :"Hello Pricing!" ,
"customData" :null
}
Finishthecreationbyadding2discountobjectswecreatedaboveinsidethememberDiscounts array.If
weweretohaveaconfiguration whichsumofalllineitemsequalsto100,00,thecalculationwouldlook
likethis:
Ontheotherhand,ifweweretousethose2discountsinaserialcontext,anillustratedflowofthecalcu-
lationwouldbethefollowing:
3.4AttributeLevelDiscount
ThistypeofdiscountcontainsthelineitemattributenameinthediscountCharge property,whichisthe
meansoftargetingalineitemattributefromtheConfiguration. ThediscountPrice propertydetermines
whichpricethediscountaffects-salesorlist.TheTypepropertyhasanoptioncalledoverride,which
replacesthecurrentlistorSalespricebasedonthediscountPrice propertyvalue.Therewasnochange
donetotheamountproperty.
Anexampleofthenewdiscounttype:
{
"discounts": [
{
"discountCharge": "li2 recurring",
"chargeType": "recurring",
"type": "percentage",
"amount": 7,
"discountPrice": "list",
"version": "2-0-0",
"source": "li2"
}
]
}
Thisdiscountwouldapplytotheexistinglineitemattribute“li2recurring”.
Aswithproductleveldiscounts,attributeleveldiscountsarealsomanageable exclusivelyfromtheDis-
countsfieldandcannotbealteredfromwithintheProductConfiguration.
NOTE:AttributeleveldiscountneedstobeappliedbeforetheProductLevelDiscount.
ThechangeisapartofthenewdirectiontoseparatetheConfiguration anditsrulesfromthepricingprocess
andenablingrepricingtobedoneindependently fromevaluatingrules.
Forthediscounttoapply,theuserneedstorunthefollowinglineinthedeveloperconsole:
cscfga.ProductConfigurationBulkActions.calculateTotals(new Set<Id>{'basketID'});
3.4.1Supportfor inittypediscounts
Attributeleveldiscountscannowhaveinitsetasthetype.Thistypeofdiscountwillsetthespecified
amounttoboththesalesandlistpricesofthelineitem/charge specifiedinthediscountCharge field.Ad-
ditionally,allpreviousdiscountsappliedtothesamediscountCharge willberemovedfromthediscount
results/history. Inotherwords,inittypediscountre-initializes thelineitem/charge pricesanewbycom-
pletelydisregarding allpreviouslyapplieddiscountstothatdiscountCharge .Thesubsequent discount
targetingthesamediscountCharge willreceivethesalesandlistpricesfromthelastinittypediscount
thatwasappliedtothatdiscountCharge .
Touseinittypediscounts,aversionofatleast3-1-0mustbespecified.Thistypeofdiscountscannot
beusedinsideaparallelgroup.inittypediscountscannothavetermand/ordurationspecified.Toapply
aninittypediscounttoalineitemoracharge,setthetypepropertyofthediscounttoinit,specifythe
nameofthelineitem/charge asthediscountCharge ,andsettheamountpropertytotheamountthatwill
besetassalesandlistpriceofthelineitem/charge.
3.4.2Versioningofthediscountsfield
Withtheimplementation ofcharges(moreinChargessection),versioningofthediscountsfieldisintro-
duced.TheJSONstructureversionistrackedintheversionfieldofeachDiscountelement.Someprevious
Configurator versionsdidn’tsupportversioning,andtosupportthat,intheabsenceoftheversionfield,ver-
sion1-0-0isassumed.Version2-0-0wasintroducedtosupportChargesandAttributeLevelDiscounts.
Version3-0-0wasintroducedtosupportparalleldiscounting. Version3-1-0wasintroducedtosupport
initdiscounting.
Thedifferences betweentheversions:
•In1-0-0,thediscountCharge fieldcanholdvaluesoneOff,recurring(indicatingcorresponding charges
attheproductlevel)orthenameofaLineItemAttribute.ThediscountCharge can’treferencea
Charge.TherecurrenceoftheLineItemAttributeisimplicitfromitsdefinition.
•In2-0-0thediscountCharge canhavethevalues__PRODUCT__ ,orthenameofaLineItemAttribute
oraCharge.TherecurrenceoftheProductLevelprice,LineItemAttributeorChargemustbestated
inthechargeType. IncaseofLineItemAttributes,thechargeType mustmatchtherecurrenceofthe
LineItemAttributesdefinition.Recurringoffsetisalsoavailableforthisversion.
•In3-0-0,thefollowingfieldscanbeadded:
–recordType -Requiredfieldwhichindicatesdiscount’srecordtype,andcontainseither‘single’
or‘group’.Thisvaluedetermines theavailabilityofotherdiscountfields.
–evaluationOrder -Fieldavailableonlyforgroupeddiscounts.Itcancontaineither‘serial’or‘par-
allel’.Theevaluationorderwillbeappliedtoallmemberdiscounts.
–memberDiscounts -Fieldavailableonlyforgroupeddiscounts.Containschilddiscountsinan
array.
•In3-1-0thetypekeycannowalsohavetheinitvaluetosupportinitdiscounting
Configurator allowsmixingofdifferentversionsofDiscountelementsandwillnotupgradethemunless
askedto(usingtheProductConfiguration.Discount. upgradeToCurrentVersion API).Upgradestointerme-
diateversionsanddowngrades arenotsupported.
3.5Charges
ChargesareanalogoustoLineItemAttributes,butsavedasaJSONstructureinadedicatedtextfieldonthe
ProductConfiguration record.Theaimistoadvancetowardsseparatingtheconfiguration/rules execution
frompricingprocessesinConfigurator. ThatmeansthatChargesarenotmeanttobemanagedusing
Configurator rules,butinjectedoutsideusingotherbusinesslogic.
Implementers ofotherbusinessprocessesmayusetheChargeAPIstomanagethemonahighlevel,or
theymaydescendtoalevelbelowandmanagethemusingtheDiscountsstructure.
3.5.1Chargesfield
TheChargesfieldisalistofLineItemChargesserializedintoJSON.Valuesstoredinthefieldmustconform
tothedefinedstructure:
{
"charges" :[
{
"source" :"NewCharge" ,
"salesPrice" :24,
"name":"ChargesTest" ,
"listPrice" :0,
"description" :"Basic sales price" ,
"chargeType" :"oneOff" ,
}
]
}
NOTE:Thechargesfieldisgeneratedfromthediscountsfieldandcannotbeedited.
TheformaldefinitionoftheChargestructure(expressedinTypeScriptis:
typeChargeType ="oneOff" |"recurring" ;
typeCharges =Charge[] ;
interface Charge {
/**
* A short, machine-readable identifier for the charge
* - akin to Line Item Attribute name
*/
name:string;
/**
* A description, typically used for rendering the charge line item in
* quotes etc.
* If it represents a i18n-able label key, the key should be surrounded
* by <# and #>
*/
description :string;
/**
* Reference to the source of the charge. With integrations to the PPM,
* it could be the charge id.
*/
source:string;
/**
* The list price
*/
listPrice :number;
/**
* The sales price - the final price arrived at after applying discounts
* to the sales price
*/
salesPrice :number;
/**
* either "oneOff" or "recurring"
*/
chargeType :ChargeType ;
/**
* Additional data for applications using the charges feature.
* Use this field to store UI information, data pertaining to
* customer-specific processes, etc. The value has no effect on the
* charge calculation mechanism within the Configurator, but can help
* customer applications.
* To help multiple applications or application modules isolate their
* data from one another, each application should use an application key
* and store its data in this structure under its key.
* The value is stored as a string which can be further deserialised
* into typed data of arbitrary structure.
*/
customData ?:{ [key:string]:value:string};
}
3.5.2Definingcharges
WithinConfigurator, chargesgetcreatedbecauserecordsintheDiscountfieldcreatethem.Thisistoallow
mixingsourcesofchargesanddiscounts(e.g.fromthePricingRulesEngine,andfromtheDealManage-
ment)inawaythatminimizesthesetofrulesoneneedstohaveinmindwhenusingthefacility,andallows
anunambiguous resolutionofpotentiallyconflictinginformation. Atthestartofthecalculationprocess,
thelistofchargesisclearedandeachchargegetsrecreatedfromanelementintheDiscountsfieldoftype
override.Thissetstheinitialpriceforachargewhichcanlaterbediscounted. Listpriceandsalesprice
needtobesetseparatelywithoverrideelements.IfthediscountCharge isthesameasanexistingLine
ItemAttributeitwilloverwriteit’sprice.IfdiscountCharge doesn’texist,anewchargeiscreated.
3.5.3Discountingcharges
Chargesaresubjecttoexactlythesamediscounting algorithmasLineItemAttributes.
AdiscountreferencesachargebynameandchargeType. Foradiscounttobeappliedtoacharge,thedis-
count.discountCharge mustmatchcharge.name anddiscount.chargeType mustmatchcharge.chargeType.
ChargeswiththesamenamebutadifferentchargeTypes areallowed,butLineItemAttributesmustbe
uniquebyname.ItispossibletoaddachargetoanexistingLineItemAttributebutitwillnotcreateanew
charge.
Listpriceandsalespricearemanagedseparately.Atnopointdoesachangeinoneimplyachangeinthe
other.
Forthediscounttoapply,theUserneedstorunthefollowinglineinthedeveloperconsole:
cscfga.ProductConfigurationBulkActions.calculateTotals(
new Set<Id> { 'basketID' }
);
NOTE:Unlikepercentage discountsthatcanbeinherited,chargesarenotinheritable.
3.5.4Pricingstatus
ThePricingstatuscanhavetwovalues:CurrentorRequiresupdate.
Allprice-affecting changessetthepricingstatustoRequiresupdate.ThePricingstatusupdateispropa-
gatedfromrelatedproductstoparentproducts.
InordertosetbackthestatustoCurrent,theuserneedstoedit/savetheproductconfiguration orrunthe
followinglineinthedeveloperconsole:
cscfga.ProductConfigurationBulkActions.calculateTotals(
new Set<Id> { 'basketID' }
);
3.6BasketLevelCharges
AProductBasketcanactasadiscountholder,allowinguserstocreateBasketLevelCharges.
Charge-creating discountscanbeaddedtothediscounts__cfieldbyfollowingthesameDiscountstructure
usedbyAttributeLevelCharges,withafewexceptions:
•Discount’sversionmustbegreaterthan1-0-0
•Discountchargecannotbe“__PRODUCT__”
•Oneoffistheonlyavailablechargetype
•Discounttypemustbesettooverride
JSONExample:
{
“discounts” :[
{
"version" :"2-0-0",
"type":"override" ,
"chargeType" :"oneOff" ,
"source" :"added",
"discountCharge" :"Configuration charge" ,
"discountPrice" :"sales",
"description" :"Configuration charge" ,
"customData" :null,
"amount" :100
}
]
}
3.7Daterange
DatesAvailableisafeatureoftheProductConfigurator thatallowsaUsertospecifyaparticulardaterange
thataproductcategory/definition/offer istobeavailablefor.CertainProductsmayonlybesoldduringa
specificwindowoftime,ormaynotbeavailableafteracertaindate.TheDateRangecustomobjectis
includedintheCloudSense Configurator package.However,itisadvisabletocreateatabbeforecreating
adaterange.TheDateRangecanthenbeusedinProductCategories, ProductDefinitionsorOffers.
3.7.1Createadaterange
TocreateanewDateRange,opentheDateRangeshometabandpressthebuttonmarkedNew.
Thefollowingtableoffersdescriptions oftheDateRangefields:
Field Description
Start StartdatefortheDateRange.
End EnddatefortheDateRange.
GeneratedName Willbefilledautomatically uponsaving.Fieldiseditable,butno
changetoitwillbesaved.
AgoodpracticeistokeepanoteofthegeneratedDateRangename,whichisusefulwhileselectinga
daterangefromDatesAvailableonCategories, DefinitionsandOffers,asonlythegeneratednamewillbe
visible,andnottheentireDaterange.
IftheStartdateiskeptblank,buttheEnddateisentered,thenthisdaterangeimplies‘alreadyactivebut
willendonthespecifieddate’.
Ontheotherhand,ifthestartdateisenteredandtheenddateiskeptblank,thisimplies‘muststarton
specifieddatebutcanremainactiveindefinitely’.
3.8EligibilityRules
Justasprofilepermissions controlwhatkindofUser(profiles)canhaveaccesstowhich
ProductCategory/Definition/Offer, theEligibilityrulesdeterminewhatkindofclientcanhaveaccesstoa
ProductCategory/Definition/Offer. AnotherexampleofwhentousetheEligibilityRuleiswhenyouwant
torestrictthesaleofaparticularproducttoonlycertaintypesofcustomers.
Inessence,theydeterminethecriteriaforwhichaProductCategory/Definition willbeavailable.Itcould
bewhatkindofclient/account canhaveaccessbutalsowhichOpportunities, Contactsetc.Anyfieldfrom
Opportunity orfieldfromlooked-upobjectcanserveascriteria.
EligibilityRulesareevaluatedagainsttheProductBasketobjectwhereapplicableaswell.
Keepinmind:
•BasketEligibilityRulesareevaluatedonlyagainstexistingProductBasketrecords(i.e.addinganew
ProductConfiguration/Offer toanexistingProductBasket),sincetheProductBasketIdisneededfor
EligibilityRulestogetevaluated.
•Opportunity BasketscanbeevaluatedwithEligibilityRulestargetingtheOpportunity Objectand
ProductBasketObjects.ItisuptoProductDesignertodeterminewhichObjectwillbeinvestigated
intheuserjourneyand,accordingtoit,createanEligibilityRule.-
NOTE:AnEligibilityRulethattargetsaProductBasketcanalsoinspectOpportunity fields
throughEligibilityCriteria.Pleaseseeexamplesattheendofthissection.
EligibilityrulessetonaProductCategory;ProductDefinitionandOffersarecheckedfor:
•NewBasket(NewProductBasketbuttononanAccountorOpportunity)
•EditProductConfiguration onBasket(EditiconnexttotheProductConfiguration)
•Addnewproductconfiguration toexistingbasket(NewProductConfiguration buttononaProduct
Basket)
3.8.1Eligibilityrulecriteria
Eligibilityrulecriteriaareusedasconditionswhichwilldeterminewhetheracertainopportunity oraProduct
Basketcanhaveaccesstoacertainproduct.
Thefollowingtableoffersdescriptions oftheEligibilityCriteriafields:
Field Description
EligibilityRule Afieldautomatically filledwiththenameoftheEligibilityrule.
Field Thenameofthefieldwhosevaluewillbeusedforevaluation.
Field Description
Operator Thefollowinglogicaloperatorsareavailable:equals,isnot,isgreater
than,isgreaterthanorequalto,islessthan,islessthanorequalto,
startswith,endswith,contains,doesnotcontain,isin,andisnotin.
Value Comparison value.
Combining logicforeligibilityrules
Oneeligibilityrulecanholdmorethanonecriterion.Theycanbecombinedusinglogicaloperators(AND,
ORandNOT).
3.9Offers
Configurator enablesthecreationofProductConfigurations inadvance,sotheycanbeaddedtotheBasket
withoutanyconfiguration bytheSalesperson.AnOfferisasetofpreconfigured productsofferedforsale.
Example1 Example2
Example:TheSalesAgentmustsetitupmanually
duringatelephonecallwithaCustomer(selecta
category,sub-category ifany,configureproducts…)Example:TheSalesAgentusespredefinedsetsof
Productswhencreatingabasket,thussavingtime
ontheconfiguration itself.
TheQuantityoftheProductConfiguration canbeedited.
Duringtheconfiguration process,aSalesperson onlyneedstoselecttheappropriate Offer.Offersare
displayedatthebottomofthepagewhencreatingnewconfigurations.
Sincetheconfiguration alreadyexistsintheOfferitself,theBasketwillbecreatedimmediately afterselec-
tionontheOffer.
NOTE:Redirection tothebasketpagemightnotalwaysworkcorrectlyafteraconfiguration has
beencreatedwithanOffer.Inthatcase,theAccountpageshouldberefreshed,andthenewly
createdbasketwillbevisibleandcanbeaccessed.
OffersarecreatedbyaccessingtheoffertabandclickingNew.
Thefollowingtablecontainsdescription oftheOfferfields:
Field Description
OfferName TheSalesUserwillseethisnameduringproductconfiguration.
Description DescribetheOfferhere.
Active AnOffermustbeactiveinordertobeusedduringproduct
configuration.
DatesAvailable Isusedtosetadaterange,torestricttheOfferforafixedtimeperiod.
EligibilityRule Choosefromexistingeligibilityrulesinordertorestrictthesaleto
qualifiedcustomersonly.ToreadmoreonEligibilityRulesconsult
thesectionEligibilityRules.
Sequence SetstheorderinwhichtheoffersaredisplayedtotheSalesuser.
SharedContextConfiguration
(Deprecated)Propertynotinuse.
Template(Deprecated) Propertynotinuse.
Content Propertynotinuse.
TheoffercanbeassociatedwithaProductcategory.Todothat,anewOfferCategoryAssociation needsto
becreated.Thisassociation willhaveanautomatically generatednameandwillbevisibleontheselected
Productcategorydetailpage,intheOfferCategoryAssociations section.
Addingconfiguration totheofferworksthesameasaddingaconfiguration toabasket.
Anoffercannotbeusedtocreateanofferconfiguration.
NOTE:Tomakesurethattheconfiguration createdfromanofferwillbesettothecorrectstatus,
applythefollowingJSONsetting:
1.GotoSetup
2.Inthe‘QuickFind’field,searchfor‘CustomSettings’andclickonittoopen‘CustomSettings’
3.NexttotheJSONsettingswiththecsutilprefix,clickonManage
4.AddaNewsettingwiththenameCloneConfigurationSettings andtheJSONconfiguration {“con-
figStatusChangeRequired”:false} .
NOTE:IfanOfferisassociatedwithaConfiguration thathadanAttributesetasaLineItem
duringOffercreation,everytimethisOfferisusedforBasketcreation,thisAttributewillbe
listedamonglineitems–eveniftheAttributeDefinitionfromwhichitwasmadewasturned
intoanon-lineitem.SameappliesforotherfeaturesonAttributesandProductdefinitions. For
example,ifaProductDefinitionhadaDefaultContractTermsetto1atthetimeofassociating
itwiththeOffer,theBasketcreatedusingthisOfferwillholdtheDefaultContractTermsetto
1-eveniftheDefaultContractTermwassettosomeothervalueafterOffercreation.
3.9.1Creatinganoffer
TheoffercanbeassociatedwithaProductcategory.Todothat,anewOfferCategoryAssociation needsto
becreated.Thisassociation willhaveanautomatically generatednameandwillbevisibleontheselected
ProductcategorydetailpageintheOfferCategoryAssociations section.
Addingaconfiguration totheofferworksthesameasaddingaconfiguration toabasket.
Anoffercannotbeusedtocreateanofferconfiguration.
3.9.2Usingtheoffer
OncetheOfferiscreatedandisassociatedwithacategorythathastheconfiguredproducts,itisreadyfor
use.Atthetimeofplacinganorder,theSalesUserwillselecttheoffer,anditwillbeaddedintotheProduct
Basketbythesystem.Ifnecessary,itcanthenbeeditedorcopiedlikeallotherproductconfigurations.
AnOffer‘freezes’thestateofProductDefinitionsandAttributedefinitions(andtheirrelationships, rules,
etc.)atthetimewhenitiscreated.AnychangestoProductDefinitionsorAttributedefinitions,usedfor
Offercreation,won’tbepropagated totheOffer,andtheywon’tbepropagated totheBasketcreatedby
thatOffer.IfanOfferisassociatedwithaConfiguration thathadanAttributesetasaLineItemduringOffer
creation,everytimethisOfferisusedforBasketcreation,thisAttributewillbelistedamonglineitems–
eveniftheAttributeDefinitionfromwhichitwasmadewasturnedintoanon-lineitem.Sameappliesfor
otherfeaturesonAttributesandProductdefinitions. Forexample,ifaProductDefinitionhadaDefault
ContractTermsetto1atthetimeofassociating itwiththeOffer,theBasketcreatedusingthisOfferwill
holdtheDefaultContractTermsetto1-eveniftheDefaultContractTermwassettosomeothervalue
afterOffercreation.
WARNING:ChangesondefinitionsmayleadtoinvalidBaskets,especiallyifaBasketisbeing
editedaftercertainchangeshavebeenappliedtodefinitions. Ifsuchchangesmustbemade,
thenthefirststepwouldbeeithertoupdatetheOffer,ortocreateanewone.
WhencopyingOffersintoBaskets,thetotalpricewillbecalculatedasynchronously, inabatch.Therefore,
immediately aftertheOfferhasbeenadded,theTotalpriceoftheBasketwillremainthesameasbefore
andwillbeupdatedafterashortdelay.ToseethechangesdeliveredwiththeOffer,refreshtheBasket
Detailpageinthebrowser.
Tomakesurethattheconfiguration createdfromanofferwillbesettothecorrectstatus,applythefollowing
JSONsettingwiththenameCloneConfigurationSettings andtheJSONconfiguration
{“configStatusChangeRequired”:false} undertheJSONSettings(namespace prefixcsutil).Usingthis
maycauseinconsistencies withcloningofbaskets.
3.9.3Offercompilationforbettercloneperformance
AnewfeatureforcompilingoffershasbeenaddedtoConfigurator. Compilingofferswillcompiletop-level
configurations insideanofferandsaveallnecessarydataforcloningitandallitsdescendant configura-
tions,attributesandattributefieldsinsideanattachment. Duringcloning,compiledtop-levelconfigurations
willbeloadedfromtheattachment insteadofbeingrecursivelycollectedinsideagraph,whichshouldre-
sultinaperformance increase,especiallyforlargeconfiguration hierarchies. Tocompileanoffer,invoke
ProductConfigurationBulkActions.compileOffer(‘offerId’); withthedesiredofferId.
3.9.4APIimprovementsforbetteroffercloningperformance
Cloningpackageswithouttheirslottedconfigurations aswellascloningslottedpackageconfigurations to
anycontainerhasbeenenabled.Thisallowstheimplementation toutilizeparallelexecutionofcloninga
packageandallitsconfigurations toanydesiredcontainerandhenceincreasethecloningperformance.
UsethenewshallowCopy optionwhenconfiguring theCopyConfigurationsActionBuilder tospecifythat
onlyapackageoraslottedconfiguration shouldbecloned.
ProductConfigurationBulkActions.createCopyBuilder(
new Set<Id> { 'configurationOrPackageId' }
).targetBasket('destinationBasket.id').shallowCopy().runBatch();
Shallowcopyenablescopyingofapackageorapackagememberconfigsindependently. Therefore,cre-
atedcopytasksareunawareofpreviouspackagecontentsandconfiguration slots.Thismeansthatifthe
shallowcopyoptionisusedforutilizationofparallelexecution,additionalpost-processing taskforconnect-
ingnewconfigurations tonewpackageslotsisnecessary.
3.10Import/Export
CloudSense ProductConfigurator supportstheexportandimportofdatabetweenSalesforceorgsandfor
useasabackupmechanism. Therearetwowaysinwhichthiscanbeachieved-usingJSONorusingXML.
BestPractice:WhenexportingProductCategoriesorProductDefinitions, makesureanyLookupQuery
usedislinkedtoatleastoneattributethatreferencesit.ThiswillensurethattheLookupQueryisincluded
intheexportandimportonthedestination org.
3.10.1UsingJSON
WiththeJSONexport/import feature,asingleorsetofproductdefinitions,productcategoriesandoffers
canbeexportedintoaJSONfileandimportedwhereneeded.InordertouseJSONexport/import itshould
beinstalledasaseparatepackage.
JSONimport/exportwizard
JSONexport/import isbuiltaroundSalesforcefeatureswhichallowdatatobeencodedasJSONstrings,
andintrospection featureswhichallowobjectsandfieldstobeenumerated andmanipulated dynamically.
ThecompleteUserGuideforJSONExport/Importisavailableseparately.
3.10.2UsingtheXMLadvancedimport/exportwizard
Itisnowrecommended thatcustomersusetheJSONExportapproach.TheXMLapproachcanbeused
howeveritisnotasadvancedastheJSONExport/Import. WhenaProductCategoryisexportedusingthe
XMLfeature,thefollowingassociatedentitiesarealsoexported:
•ProductDefinitions
•AttributeDefinitions
•SelectOptions
•AvailableProductOptions(iftheAvailableProductOptionisinthesamecategory)
•Predicates,ActionsandRules
•ObjectMappingsandFieldMappings
•LookupConfigs
•LookupQueriesandLookupCriteria
•Configuration ScreensandScreenSections
•DateRanges
Pleasenotethatthefollowingareexcludedfromexport:
•Customobjects,customfieldsanddatainthosefields
•Emptycategories(onesthatdonotcontainanyproductdefinitions)
•Configuration Screenbuttons
Exportingaproductcategory
Theexportfunctionality isaccessedbyclickingtheExporttoXMLbuttonontheProductCategorydetail
screen.
Clickingthisbuttonwillautomatically startthedownloadwhichmightleadtoablankscreen.
ImportinganXMLfile
TheImportWizardisaccessedthroughtheImportlinkonAlltabs:
•Step1–SelecttheXMLfiletoimport
–ThisscreenallowstheUsertoselecttheXMLfileandaddsomeimportcommentsoranoptional
namesuffix(aspertheexistingXMLimportfunctions).Commentmustbeaddedfortheimport
tostart.
•Step2–Selectdefinitionstoimport
–TheImportActionoptionsallowUserstospecifyhowthedefinitionwillbeimported:asanew
ProductDefinition,ignored(notimported),orarchive&replaceexistingdefinitionswiththesame
name.
–TheCategoryandproductDefinitionnamesaredisplayedontheleft,andtheUserselectsthe
actionforthatdefinitionontheright.Notethatlinkbuttonsabovethelistontherightallowthe
Usertosettheimportaction(ignore,importasnewetc.)forallitemsinonego,ratherthangoing
throughalargenumberofdefinitionsmanually.
•Step3–Verifydefinitionstobeimported
–ThisscreenallowstheUsertocheckwhatistobeimported,archivedorexcludedfromthe
importbasedontheirselectionsinStep2.
–Thescreenshowstherelationship betweenproductdefinitionsandtheir‘availableproductop-
tions’usedbytheirattributes.Thisenablesausertoseeclearlywhich‘child’definitionswillbe
importedwiththeparentdefinition.
•Step4–ReviewObjectMappingsandLookupConfigurations
–ThisscreenshowswhichObjectMappingsandLookupConfigurations willbeupdatedwiththe
contentsoftheXML
–TheActioncolumnstateswhetheranexistingObjectMappingorLookupConfiguration willbe
replacedwiththeFieldMappings/LookupQueriesthatarelistedbelowitinthelist,orifanew
recordwillbeinserted.NotethatupdatesoverwritetheexistingsettingsforObjectMappings
andLookupConfigurations; theyarenotmergedwithexistingsettings.
•Step5–Re-linkimporteddefinitionstoparentsasRelatedProducts
–Duringthisstep,relatedproductsshouldbelinkedwiththeparentconfigurations ifrequired.
•Step6–ImportFinished
–Thisscreenisdisplayedattheendoftheimportprocess,anddisplaysaconfirmation message
thattheprocesshascompleted, oralertstheUserifanerrorhasoccurred.
Oncecompleted, theproductcategoriescanbeviewedintheProductCategoriestab.
3.11Multilingualsupport
3.11.1Prerequisites
Inordertousethemultilingual supporttotranslatepartsortheentireProductConfiguration flow,the
organisation needstohavetheTranslation Workbench enabled.TheTranslation Workbench needsto
haveSupportedLanguages added(e.g.English,French,Russian).Languages needtobeactiveandhave
Translator(s) added.
Thetranslationwillbedisplayedoncetheuser’sprofileissettothelocaleusingthespecifiedlanguage.
3.11.2Scopeoftranslation
Defaultpartsoftheproductconfiguration processcanbetranslated.LabelsandButtonsthatappearinthe
configuration process,andwarninganderrormessagesthatarebydefaultapartoftheConfigurator can
betranslatedintotheUser’schosenlanguage.
Allcustomelementsoftheconfiguration, likenewbuttonsontheconfiguration screen,cannotbetranslated
andarenotapartofthisscope.
Objectsandtheirfieldsthatwereuntilnowtranslatable usingtheTranslationWorkbench arestilltranslat-
ableinthesamewayasbefore.
3.11.3Translation
Afterlanguagesupporthasbeenenabledtherearetwowaysofdoingthetranslationdependingonthe
User’srequirements. Bothmethodsdescribedinthisdocumentareequallyusedinthesystem.Choosing
oneovertheotheronlydependsontheUser’spersonalpreferences.
Usingthefirstmethodmightbeeasierinsituationswhereasinglelabelorproductconfiguration warn-
ing/errormessageneedstobechanged.Forexample,changingthelabel‘Products&Offers’to‘Products’
ontheSelectCategorypagebecauseOffersarenotused.
Thesecondmethodis,incontrasttothefirst,formassivetranslationofcustomlabels.AllCustomLabels
canbeexported,translatedandimportedbacktothesystem.
Changingthecustomlabels
Inordertochangethecustomlabels:
1.GotoSetup
2.CreateandthenclickonCustomLabels(Setup>UserInterfaceforLightningExperience). Hereyou
willseealistofallavailablelabelsinthesystem.Eachlabelhasaname,shortdescription andvalue.
3.Afterclickingonthelabelyouwanttochange,theCustomLabelDetailpageappears.
HeretheUsercanaddandediteverymessagethatappearsontheProductConfiguration flow.
Byclickingonthenewbuttonoreditlink,theUserwillberedirectedtotheTranslationEditpagewherehe
canchangetheTranslationTextoftheMasterLabelTextfortheselectedlanguage.
OnlylanguagesdefinedintheTranslationWorkbench willappear.
Export/Import usingtheTranslation Workbench
Usingtheexportandimportcapabilities oftheTranslation Workbench, theUsercanexporttheentire
translatable content.
1.GotoSetup,TranslationWorkbench andthenExportsection.
2.There,clickontheexportandexportthefile.
3.Translatethefile.
4.UnderSetup,Translation Workbench intheImportsection,importthetranslatedfilethathastrans-
lationsforthedesiredlanguage.
Labels
ObjectslikeProductCategoryandProductDefinitionthatareusedintheproductconfiguration process
haveafieldLabelthat,dependingonifitisfilledornot,replacesthevalueofthenameonthedisplay
duringtheconfiguration.
ForProductCategories, ifthereisatranslationavailableinthetranslationworkbench, thenConfigurator
willusethatlabelwhentheproperuserlocaleisused.Ifthereisnotranslatedlabel,thenthenamewillbe
used.
AnAttributecannothavebilingualsupportusinglabels(thelabelfieldontheAttributeDefinitiondetail
pagealwaysreplacesthenameontheConfiguration Screen).
SinceSummer’20 thefollowingConfigurator templatecomponents cannowusecustomlabelsandtheir
overrides/translations:
•Configuration Screen(putthelabelreferenceintheNamefieldoftheConfiguration Screenrecord)
•ScreenSection(putthelabelreferenceintheNamefieldoftheScreenSectionrecord)
•AttributeLabel(putthelabelreferenceintheLabelfieldontheAttributeDefinitionrecord)
•AttributeTooltipHelpText(putthelabelreferenceintheAttributeHelpTextfieldontheAttribute
Definitionrecord)
•CSNotificationMessages (info,warning,error,success)APIincludingtheCS.markConfigurationInvalid
API
Tousealabelonanyofthesecomponents usethefollowingsyntax: <# label_api_name #> .Thelabel
APInameiscase-sensitive.
Ifalabelbelongstoapackage,prependthepackageprefixtothelabelAPIname.
Placeholders andarguments canbeusedinsidethelabels.Whencreatingthelabeltextoritsover-
ride/translation, addtheplaceholders usingtheindex(startingfrom0)surrounded bycurlybracese.g.
LabelAPIname: cardinality_error
Labeltext:Thereshouldbe{0}then{1}Commercial Product(s).
Usage:CS.markConfigurationInvalid( <# cardinality_error, 'less', 2 #> )whichwouldresultasthe
followingtextinthevalidationmessage:Thereshouldbelessthan2Commercial Product(s).
Inorderforthelabelstobeused,theymustfirstbecompiled.
1.Navigatetothe /apex/cscfga__CompileLabels Visualforce page
2.SelectthelanguagesyouwanttohavethelabelscompiledforandclicktheCompileLabelsbutton.
3.12Permissions
ProductCategoriesandProductDefinitionscanberestrictedontheprofilelevelusingthesefeatures.A
commonpracticeistodiscusswhichUserProfilescanhavewhichlevelofaccesswiththeClient.Itispurely
uptobusinessrulesandstandardsdecidedorrequiredbytheClienthimself.
Withinthisdocument,itwasoftenimpliedthataSalesUseractuallyperformstheconfiguration process.
TheSalesUsermightbeapersonwithaStandardorcustomSalesUserprofile,orwithacustomprofile.
Onceaccesspermissions areset,theywillenableordisableaccessrighttotheProductcategory/definition
atthetimeoftheconfiguration process.Theywillnot,however,enableordisableaccesstotheProduct
Category/Definition recordsthemselves.
3.12.1Restrictaccess:Profilepermissionsonproductcategoriesorproductdefinitions
The‘RestrictAccess’checkboxisusedinconjunction withtheAccessPermissions buttonontheProduct
CategoryoraProductDefinitiondetailpage.CheckingtheRestrictAccesscheckboxallowstheUserto
denyaccesstoaProductCategorytoSalesforceAdministrator withcertainprofiles.Oncetheboxhasbeen
ticked,choosetheAccessPermissions buttonfromtheProductCategory/Definition DetailScreen.Thiswill
takeyoutothenextscreen.
Fromthisscreen,wecanthendecidewhichprofilesshouldhaveaccesstotheProductCategorywhen
creatinganewProductBasketfromanOpportunity.
IMPORTANT :The‘Restrictaccessforcategory’mustbeticked,otherwisetheAccesspermis-
sionswillnotbeapplied.
NOTE:Bycheckingthe‘CascadePermissions toallChildren’box,theProfilePermissions that
aresetherewillapplytoallproductsthatareheldwithinSub-Categories oftheProductCate-
gorythatthepermissions havebeensetfor.ThisisnotapplicabletoProductDefinitions.
Onceprofilepermissionisset,itisvisibleontheProfilePermissions relatedlist.
3.12.2Removeprofilepermission
Toremoveaccess,gototheAccessPermissions screenanduntickthecheckboxagainsttheprofilesthat
nolongerneedaccesstotheProductCategory/Definition.
3.13PackagesandPromotions
ThePackageDefinitionusesitsownrecordtypeandsupportsthePackageSlotandPackageLineitem
attributetypes.ThePackageSlotattributeshouldhavetheDataTypeofString.
NOTE:Packagedefinitionsshouldnothavearuntimeversionset.
ThePackageSlotattributeutilisesonlythefollowingattributefeatures:
•Max
•AvailableProductOptions
CurrentUserExperience
AProductDesignercreatesaPackageDefinitionandinitdefinesoneormorePackageSlots.
ForagivenPackageSlot,theDesignerdefineshowmanyProductscanbeaddedtoit(usingtheMaxfield,
whereMaxrepresentsthemaximumnumberofconfigurations thatcanbeaddedtotheslot).Exactlywhich
ProductsorCategoriesshouldbeavailableforselectionisdetermined usingtheAvailableProductOptions.
Atruntime,PackageDefinitionswillbeavailableintheirown‘relatedlist’namedProductPackages,thus
beingvisuallyseparatedfromstandardCategories, ProductsandOffers.
OnceaPackagehasbeenselectedfromtheselectionscreen,thecurrentdesignistotaketheusertothe
Basketdetailpage.Somediscrepancies onthisbehaviourhavebeennoted,andincertaincasestheuser
willberedirectedtotheoriginalobjectfromwhichtheconfiguration hasbeencreated.
AfterthePackagehasbeenaddedtotheBasket,theuseraddsProductstothePackageSlots.Fromhere,
thestandarduserjourneyiscomposedof:
1.Productselection
2.Productconfiguration
AfterclickingFinish,theUserisredirectedtotheBasketdetailpagewheretheProductisplacedwithinthe
Slottowhichithasbeenadded.
Packages,PackageSlotsandConfigured Productsarerepresented ontheBasketdetailpageasshownin
thisimage:
•Packagesarerenderedwitha‘package’iconthatdistinguishes themfromnon-packaged toplevel
configurations
•Thenamedisplayedforthepackageconfiguration willbethelabelsetonthepackagedefinition.If
labelisnotdefineditwillbenamedbythedescription ofthepackagedefinition.Ifnoneofthoseare
defined,thepackageconfiguration willhavethesamenameasthepackagedefinition.
•ThenumbertotheleftofthePackagerepresentstheConfiguration Ordernumber.ProductConfigu-
rationswithintheSlotsarenotcountedagainsttheConfiguration Ordernumber.
•PackageSlotsarealwaysvisiblewiththe‘puzzle’iconindicatingtheirrole
•PackageSlotshaveanactionicon(+sign)toaddaConfiguration intotheslot(unlesstheslot’sMax
propertyhasbeenreached)
•APackagecanbeadded,removedorclonedwithintheBasket
•RemovingapackagewillalsodeleteConfigurations intheSlots
•CloningaPackagewillclonetheConfigurations intheSlots
•Configurations inSlotssupportallthestandardusecases:
–Newconfigurations canbeaddedintopackageslotspreviouslycreatedonaBasket.Thenum-
berandtypeoftheseconfigurations arelimitedbyPackageSlotdefinition(MaxandAvailable
ProductOptions).
–AConfiguration inaslotcanbecopiedwithinthesameslot
–AConfiguration inaslotcanbedeleted
•Afterchangingthecontentsofapackage,itwillberevalidated andthetotalswillberecalculated.
Sometimes abrowserrefreshisrequiredfortheupdatestobedisplayedontheBasketpage
$Packageand$PackageSlot referencescanbeusedinactions,calculations andpredicates. Pleasefind
additionaldetailsinthe$References section.
The$Packagereferencecanbeusedinpredicates;additionaldetailscanbefoundintheEvaluateExpres-
sioninPredicatesection.
Anaction‘SetPackageFieldAction’canbeusedagainstpackageslots.Pleasefindadditionaldetailsin
theSetPackageFieldActionsection.
NOTE:AftertheadditionofaproductintothePackageSlot,theproductwillinherittheLineItem
BillingFrequency, LineItemRecurrence Frequency, ContractTermandContractTermPeriod
fromthePackage.KeepthisinmindasitisreflectedontheBasketDetailPageintheform
oftheamountsbeingcharged.EachProductConfiguration alsoinheritstheQuantityfromthe
Packageaswell.ThisappliesonlyonviewontheBasketdetailpage,nottheproduct’sProduct
Configuration itself.
IMPORTANT :DuetotheMinfieldbeingdeprecated, insteadofsettingtheMinto1,itisabetter
solutiontomarkitasrequired.Otherwise,aftercloning,thepackagewillbeinavalidstatedue
tothecloningprocessignoringtheMinfield.
3.14LocaleSupport
Configurator supportsthedisplayformatsfordateandnumericdatatypesintheconfiguration process(on
theconfiguration screen).
Localisation willapplytothefollowingnumericdatatypes:Integer,DecimalandDouble.
FullysupportednumericLocalesare:
•English(UnitedKingdom)
•English(UnitedStates)
•English(India)
•English(Singapore)
•Finnish(Finland)
•German(Germany)
•French(Belgium)
•Dutch(Belgium)
•Swedish(Sweden)
FullysupporteddateLocalesare:
•English(UnitedKingdom)
•English(UnitedStates)
•English(India)
•English(Singapore)
•Finnish(Finland)
•German(Germany)
•French(Belgium)
•Dutch(Belgium)
•Swedish(Sweden)
NOTE:LocalesFrench(Belgium)andDutch(Belgium)arenotsupportedfornumericdatatypes.
Ifneeded,intheUXengine,acustomconfiguration screencanbeusedalongwithasnippet
which‘uses’theGermanLocaleinstead(sinceGermanandbothFrench(Belgium)andDutch
(Belgium)havethesameformatmask):
if (UserContext && UserContext.locale) {
if (UserContext.locale === 'fr_BE') {
CS.DataConverter.setUserLanguage("de");
} else {
CS.DataConverter.setUserLanguage(UserContext.locale.substr(0, 2));
}
} else {
// explicit if UserContext.locale does not exist
CS.DataConverter.setUserLanguage("de");
}
Warning:UsingtheCS.DataConverter.setUserLanguage("de"); mightnotworkproperly.
3.15AsyncTasksimplementation
AsynctasksareusedforMACD(Move,Add,Change,Delete)processes.ThesearehandledusingtheCS
Utilitiespackage.Formoreinformation, pleaserefertotheCSUtilitiesUserGuide.
3.16NotificationsonsignificantConfiguratorevents
3.16.1PublishedMessages
Tomakeuseofthesemessages,youmustwriteamessagesubscriberclassinApexandregisteritwith
thecsutilpackagetoreceivecertainmessages. Eachmessagewillhaveadditionalinformation onwhat
happenedinthepayload,andeachtypeofmessagewillhaveitsownpayloadstructure.Theclassmust
beabletolookintothepayloadtogetthecontextualinformation outofit.
Eachmessageispostedtoatopic,whichallowstheseparationofpublishersandsubscribers intologi-
calgroups.Eachmessagealsohasasubject,identifyingthetypeofmessage(i.e.thetypeofeventthat
occurred).Subscribers mustspecifyexactlyonetopicthey’reexpectingmessageson,andtheycanseta
filterforsubjectsthey’reinterestedin.Moreinformation onsubjectfilteringwillbeprovidedinthe“Filtering
messagesforyoursubscriber” sectionbelow.
3.16.2Writingamessagesubscriber
AmessagesubscriberisanApexclassthatextendsthecsutil.ASubscriber class.
Example:
global class DemoSubscriber extends csutil.ASubscriber {
public override void onMessage(
String topic,
String subject,
Map<tring, Object> payload
) {
System.debug(
'Topic: ' + topic + '; Subject: ' + subject
+ '; Payload: ' + Json.serialize(payload)
);
}
}
Theclassmustbedeclaredglobal,soitwouldbeinstantiable fromwithinthecsutilpackage.
3.16.3Registeringamessagesubscriberclass
Toregisteraclassasasubscriber,anentrymustbecreatedintheMessageSubscription custommetadata:
1.OpenSetupandfindtheCustomMetadataTypesentry
2.ClicktheManageRecordslinknexttoManageSubscription
3.Onthenextpage,clickNew
4.Typeinalltherequireddata:
•ALabelshouldbedescriptiveofwhatyoursubscriberdoesandtheNamewillbegeneratedforyou
fromthelabel.TheCodingstylerequiresthatAPInamesforObjects(asubscription isanObject)use
capitalinitials,e.g.My_Subscription.
•TheClassNameshouldbefullyqualified,withthepackageprefix(incaseyouaredevelopingaman-
agedpackage).
•SubjectandTopicallowforfilteringofmessagesthatwillbepublishedtoyoursubscriber.
•Sequenceletsyoudefinetheorderinwhichsubscribers receivethemessage.
•ProtectedComponent letsyoulocktherecordagainsteditingonceyou’vereleasedyourmanaged
package.
•TicktheActivecheckboxtoindicateitisactive(Thisneedstobeaddedtothelayout)
3.16.4Filteringmessagesforyoursubscriber
ThefirstlineofmessagefilteringistheTopic.Thetopicnameunderwhichasubscriberisregisteredand
thetopictowhichamessageispublishedmustmatchexactly,includingthecharactercase.Thetopicis
generallyusedtoidentifythepublisherorthefunctionalareatowhichthemessagespertainto.E.g.an
identifierrelatingtotheproductpublishingmessagesisagoodtopicname.Therearenoconstraints asto
whichcharacterscanbeusedinatopic.
ThesecondlineinmessagefilteringistheSubject.TheSubjectshouldidentifytheparticularmessageand
thestructureofthepayload.Asubscribershouldbeabletoassumetheexistenceofcertainkeysinthe
payloadbasedonthesubject.
WhenregisteringasubscriberusingaMessageSubscription custommetadatarecord,thesubjectfieldcan
bepopulatedbyanyof:
•Asinglesubjectname
•Acomma-separated listofsubjectnames
•A*character-thesubscriberwillreceiveallmessagespublishedtothetopic.
Subjectnamesinthelistaretrimmedbeforematching,soyoucouldseparatethemwithacommaanda
spaceforbetterreadability. Trimmedsubjectnamesarematchedcase-sensitively. Itisillegaltoleavethe
Subjectfieldempty,anditisillegaltohavealistofnamedsubjectsandincludethe*inthelist.
Examples:
Subscriberregistration to
subject PublishedsubjectMessagepublishedto
subscriber

# 1 * Demosubject y

# 2 Demosubject Demosubject y

# 3 Demosubject1,Demo

subject2Demosubject2 y

# 4 DemoSubject Demosubject n

# 5 DemoSubject,* DemoSubject n

# 6 Demosubject n

Inexamples5and6,theregistration willberecognisedasillegalandwillnotbeconsideredformatching.
Youwillbeabletofindamessageinthedebuglogaboutthis.
3.16.5Publishingyourownmessages
Thepublish/subscribe mechanism incsutilisnotlimitedtoyoureceivingmessages.You’llbeabletopublish
yourownaswell.
Topublishamessage,usethepublishmethodincsutil.MessageBroker class.Anexampleofuse:
Map<tring, Object> payload = new Map<tring, Object> {
'My information' => myId
};
csutil.MessageBroker.publish('My topic', 'My subject', payload);
Thiswillpublishthemessagetoallsubscribers registeredtotheMyTopictopicandtotheMySubject
subject.Themessagepayloadwillbethepayloadobject.
3.16.6Configuratormessagesandtheirpayloadstructures
ProductConfigurator willpublisharangeofmessageswhensignificanteventsoccur.
AllmessagesarepublishedundertheProductConfiguration topic.
ProductConfiguration deletion
ApackageorarootproducthasbeendeletedintheBasketortheOfferpage,orusingtheApexAPI;a
relatedproducthasbeendeletedintheBasketortheOfferpage,usingtheconfiguration page,orusing
theApexAPI.
Subjectvalue:Deleted
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _DELETED
Payloadstructure:
Key Valuetype Valuedescription
Configs Product_Configuration __c[]ThelistofProduct_Configuration __cobjectsthat
weredeleted.
AConfiguration isabouttobesaved
AConfiguration hasbeenreceivedforsavingandisabouttobestoredinthedatabase.Examinethe
Configurations inthepayloadandmodifythemforyourbusinessrulesandavoidusingtriggers.Ifyou
needtomodifytheConfiguration, AttributesorAttributefieldsbeingsaved,thisistherightplacetodoso
withoutneedingadditionalDMLstatements.
•Subjectvalue:BeforeSaveV2
•Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT_BEFORE_SAVE_V2
•Payloadstructure:
Key Valuetype Valuedescription
RootConfig Product_Configuration_-
_cTherootconfiguration forthehierarchy
beingsaved.
ConfigsByKey Map<String, Product_-
Configuration__c>Allconfigurations beingsaved,mappedby
theirkeys.KeysareusedinsteadofIds
becausewhensavingnewConfigurations
theirIdsarenotyetknown.
AllConfigs List<SObject> ListofallProduct_Configuration __c
objectsbeingsaved.
AllAttrs List<SObject> ListofallAttribute__cobjectsbeingsaved.
AllAttrFields List<SObject> ListofallAttribute_Field__cobjectsbeing
saved.
ConfigIdsToDelete List<Object> WheneditinganexistingConfiguration
andsomerelatedproductsweredeletedin
theprocess,thisfieldwillcontainall
Product_Configuration __cobjectsbeing
deleted.Regardless ofthis,whenthe
actualdeleteoccurs,anothermessage
withthesubjectDeletedwillbepublished.
AttributeDefinitionsMap Map<Id,Attribute_-
Definition__c>Definitionsofallattributes,mappedby
theirIds
AdditionalObjects List<Map<String,
Object>>Additionalobjectsbeingsaved.Can
containpackageconfiguration fieldsand
packageslotsandlineitemsinformation.
Container SObject EithertheProduct_Basket__corthe
Configuration _Offer__cobjectthatwillbe
thecontainerfortheConfiguration being
saved.
AConfiguration hasbeensaved
Aconfiguration hasbeenreceivedforsavingandhasbeenstoredtothedatabase.Examinetheconfigu-
rationsinthepayloadandmodifythemforyourbusinessrulesandavoidusingtriggers.
•Subjectvalue:AfterSaveV2
•Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _AFTER_SAVE_V2
•Payloadstructure:identicalasforBeforeSaveV2
NOTE:AstheAfterSaveV2 payloadstructureisidenticaltotheBeforeSaveV2, itscontentsare
alsoidentical.Foranychangesmadethroughtriggers,anadditionaldatabasequerywillneed
tobeexecutedinthemessagesubscriber.
AfteraConfiguration hasbeenrevalidated usingtheApexAPI
AConfiguration hasbeenrevalidated. ThishappensinmanyprocesseswheretheConfiguration changes
withorwithoutitbeingedited.E.g.afterConfigurations werecloned,movedin/outofpackagesetc.
Subjectvalue:ConfigRevalidated
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT_CONFIG_REVALIDATED
Payloadstructure:
Key Valuetype Valuedescription
Config cscfga.ProductConfiguration Therootconfiguration forthehierarchy
beingrevalidated.
DirtyConfigurations weresavedtothedatabase
Afterchangingthepackagemembership ofoneormoreConfigurations, theAPIUsermustpersistthe
changedconfigurations tothedatabase.Whenthathappens,thismessagewillbesenttosubscribers.
Subjectvalue:DirtyConfigsSaved
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _DIRTY_CONFIGS_SAVED
Payloadstructure:
Key Valuetype Valuedescription
Configs cscfga.CDO.ProductConfiguration[] TheConfigurations beingsaved.
DirtyPackagesweresavedtothedatabase
Afterchangingthepackagemembership ofoneormoreConfigurations, thepricetotalsandthestatusfor
thepackagemayhavechanged.TheAPIUsermustpersistthechangedpackagestothedatabase.When
thathappens,thismessagewillbesenttosubscribers.
Subjectvalue:DirtyPackagesSaved
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT_DIRTY_PACKAGES_SAVED
Payloadstructure:
Key Valuetype Valuedescription
Packages cscfga.CDO.ProductPackage[] ThePackagesbeingsaved.
AConfiguration hasbeenaddedtoaPackageSlot
AConfiguration hasbeenaddedtoaPackageSlot.Notethatasingletransaction mayseemultiplein-
stancesofthismessage,buttheymustultimatelybefollowedbytheDirtyConfigsSaved message,other-
wisethechangestopackagemembership werenotpersistedtothedatabase.
Subjectvalue:ConfigAddedToPackageSlot
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _ADDED_TO_PACKAGE_SLOT
Payloadstructure:
Key Valuetype Valuedescription
Config cscfga.CDO.ProductConfiguration TheConfiguration beingaddedtoaslot.
Slot cscfga.CDO.PackageSlot TheSlotwheretheConfiguration wasadded.
AConfiguration hasbeenremovedfromaPackageSlot
Aconfiguration hasbeenremovedfromaPackageSlot.Notethatasingletransaction mayseemulti-
pleinstancesofthismessage,buttheymustultimatelybefollowedbytheDirtyConfigsSaved message,
otherwisethechangestopackagemembership werenotpersistedtothedatabase.
Subjectvalue:ConfigRemovedFromPackageSlot
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _REMOVED_FROM_PACKAGE_SLOT
Payloadstructure:
Key Valuetype Valuedescription
Config cscfga.CDO.ProductConfiguration TheConfiguration beingremovedfromaSlot.
Slot cscfga.CDO.PackageSlot TheSlotfromwhichtheConfiguration was
removed.
APackagewasrevalidated
APackagewasrevalidated forslotcardinalityandadmissibleconfigs.Notethatasingletransaction may
seemultipleinstancesofthismessage,buttheymustultimatelybefollowedbytheDirtyPackagesSaved
message,otherwisethechangestothepackagestatuswerenotpersistedtothedatabase.
Subjectvalue:PackageRevalidated
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _PACKAGE_REVALIDATED
Payloadstructure:
KeyValuetype Valuedescription
Packagecscfga.CDO.ProductPackage ThePackagethatwasrevalidated.
Configurations werecloned
AftercloningoneormoreConfigurations usingeithertheoldProductConfigurationHelper.copyConfigurations,
theAPI_1.cloneConfiguration oranyvariantoftheProductConfigurationBulkActions.copyProductConfigsAsync
method,thismessagewillbepublishedcontainingtheinformation onoldandnewconfigs.Themessage
willbepublishedattheendofthecloneprocess.
Subjectvalue:Cloned
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _CLONED
Payloadstructure:
Key Valuetype Valuedescription
ConfigIdsOldToNew Map<Id, List<Id>> Amapwherekeysareconfiguration Ids
originallyrequestedtobecloned,and
valuesarelistsofIdscorresponding to
clonesstemmingfromthekey’s
configuration. Valuesarelistsbecause
morethanonecopycouldhavebeen
requested,inwhichcaseeachelementin
thelistwillrepresenttheIdofoneofthe
clones.
ProductConfiguration quantityupdate
ThequantityofaProductConfiguration hasbeenupdatedintheBasketortheofferpage.
Subjectvalue:
VF-ConfigContainerComponent:ConfigQuantityUpdated
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT_CONFIG_CONTAINER_QUANTITY_UPDATED
Payloadstructure:
Key Valuetype Valuedescription
AllConfigs Product_Configuration__c[] ThelistofProduct_Configuration __cobjects
whosequantitywasupdated.
ProductConfiguration update
AProductConfiguration hasbeenupdatedintheBasketortheOfferpage.
Subjectvalue:VF-ConfigContainerComponent:ConfigsUpdated
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT _CONFIG_CONTAINER _CONFIGS_UPDATED
PayloadStructure:
Key Valuetype Valuedescription
AllConfigs Product_Configuration__c[] ThelistofProduct_Configuration __crecordsthat
havebeenupdated.
Eventspublishedafterproductdefinitioncompilation
Toenhanceautomation capabilities, amessageispublishedattheendofeachProductDefinitioncompile
andattheendofthecompileprocesswhenallspecifiedProductDefinitionshavebeencompiled.Mes-
sagesarepublishedonlywhenProductDefinitioncompileisinvokedthroughtheAPIorbyclickingmultiple
ProductDefinitioncompilebuttoninProductDefinitionsListView.Followingareformatsofthepublished
messagesandtheirpayloadstructures.
Topicvalue:ProductDefinition
Subjectvalue:CompileItemFinished
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT_COMPILE_ITEM_FINISHED
Payloadstructure:
Key Valuetype Description
AsyncTaskId Id TheIdofthe
csutil__Async_Task_Data__c record
withintheProductDefinitionscompile
processisexecuted.
CompiledDefinitionId Id TheIdofthecompiledProductDefinition
CompileResult Boolean AnindicatorthatshowsiftheProduct
Definitionhasbeensuccessfully compiled.
Topicvalue:ProductDefinition
Subjectvalue:CompileFinished
Subjectconstantforcode:cscfga.MessagePublisher.SUBJECT_COMPILE_FINISHED
Payloadstructure:
Key Valuetype Description
AsyncTaskId Id TheIdofthe
csutil__Async_Task_Data__c record
withintheProductDefinitionscompile
processisexecuted.
CompiledDefinitionIds Set<Id> AsetofcompiledProductDefinitionIds.
CompiledDefinitionIdsWithError Set<Id> AsetofProductDefinitionIdsforwhich
thecompilation failed.
TheProductDefinitioncompileAPIisalsoexposedthroughacallableinterfacetoenablelooselycoupled
integrations withdifferentpackages.ThisisprimarilyaimedattheJSONexport/import packagebutcan
beusedbyothersaswell.
FollowingistheProductDefinitioncompileAPI:
Id compileProductDefinitionsAsync(
Set<Id> productDefinitionIds,
String template,
String templateName
);
Thenextcodeexampleillustrateshowcallingcodeutilizesthecallableinterfacetocallthe
compileProductDefinitionsAsync API:
Callable compileDefinitionCallable = (Callable) Type.forName(
'cscfga.ProductDefinitionBulkActions'
).newInstance();
Id taskId = (Id) compileDefinitionCallable.call(
'compileProductDefinitionsAsync',
new Map<String, Object> {
'productDefinitionIds' => Json.serialize(productDefinitionIds),
'template' => template,
'templateName' => templateName
}
);
PublisheventsafteraddingRelatedProduct,Attribute,andConfiguration Fieldsupdate
BEFORE_ATTRIBUTE_FIELD_UPDATE andAFTER_ATTRIBUTE_FIELD_UPDATE eventswillbepublishedbefore
andafteranAttributeField(Attribute_Field__c )getsupdatedrespectively. Thepayloadoftheevents
containsthewrapperoftheattributewhoseAttributeFieldisupdatedandthepropertiesobjectwhich
containstwoproperties:-fieldName-nameoftheupdatedfield-fieldValue-valueoftheupdatedfield
Key Valuetype Description
wrapper {[key:string]:string} Attributewrapper.
properties {fieldName:string,fieldValue:
string}Nameandvalueoftheupdatedattributefield.
BEFORE_CONFIGURATION_UPDATE andAFTER_CONFIGURATION_UPDATE eventswillbepublishedbeforeand
afteraConfiguration propertygetsupdatedrespectively. Thepayloadoftheeventscontainsthewrapperof
theConfiguration thatisupdatedandthepropertythatcontainsthepropertyandvaluethatwasupdated.
KeyValuetype Description
wrapper{[key:string]:string}Configuration wrapper.
property{[prop:string]:string}PropertyAPInameanditsvalue.
BEFORE_ADD_RELATED_PRODUCT andAFTER_ADD_RELATED_PRODUCT eventswillbepublishedbeforeandaf-
teranewrelatedproductgetsadded,respectively. ThepayloadoftheBEFOREeventcontainsthereference
oftherelatedproductattributeandthesuppressRules flagwhichindicatesifruleswillberunafterwards,
andthestartTimestamp. ThepayloadoftheAFTEReventcontainstheanchorRefoftherelatedproductat-
tribute,thereferenceofthenewlyaddedrelatedproduct,thesuppressRules flagandthestartTimestamp,
endTimestamp aswellastheelapsedduration.Similarly,identicallynamedeventsalreadyexistintheUX
enginewithan_ACTIONsuffix.ThosegetpublishedonaddinganewrelatedproductviatheUI.Thesenew
oneswillbepublishedregardlessoftherelatedproductbeingaddedviaUIortheAPI.
BEFORE_ADD_RELATED_PRODUCT
Key ValuetypeDescription
reference string RelatedProductreference.
suppressRules boolean Indicateswhethertherulesaresuppressed.
startTimestamp number Thetimestampatthebeginningoftheprocess.
AFTER_ADD_RELATED_PRODUCT
Key ValuetypeDescription
anchorRef string RelatedProductreference.
reference string Referenceofthenewlyaddedrelatedproduct.
suppressRules boolean Indicateswhethertherulesaresuppressed.
startTimestamp number Thetimestampatthebeginningoftheprocess.
endTimestamp number Thetimestampattheendoftheprocess.
duration number Elapseddurationoftheprocess.
3.17Supportforremoterevalidation
ThesupportfortheremoteConfigurator ServiceonHerokuhasbeenaddedtotheConfigurator package.
OneoftheendpointsallowstheServicetobeusedtorevalidatetheproductconfigurations, eitherrefer-
encedbyaSalesforceId,orsentinJSONformat.Theremoterevalidation movessomeprocessingaway
fromthesourceSalesforceorg,leavingmoreresources(CPUtime,SOQLqueries)forusebythecustom
Apexcode.
Beforetheremoterevalidation featurecanbeused,thesourceorgmustberegisteredasaclientofthe
Configurator Service.TherequiredstepsarelistedintheConfigurator ServiceUserGuideinchapters‘RSA
keypairStrategy’and‘SetupforClientsonForce.com’.
Toenabletheuseoftheremoterevalidation, theorgadministrator hastoconfiguretwoJSONsettings,one
foraccesstotheConfigurator Service,andonespecifictotheremoterevalidation process.
Iftheremoterevalidation isenabled,Configurator willtrytoinvokeiteverytimetheproductconfiguration
revalidation isrun.However,iftheremotecallfailsforanyreason,therevalidation willfallbacktothe
internal(Apex)revalidation.
TousetheConfigurator ServiceonHeroku,theorgadministrator mustaddaJSONsettingcalled
RemoteConfiguratorService ,withthefollowingproperties:
•serviceUrl(string,required)
–baseURLoftheremoteConfigurator Serviceinstance
•username(string,optional)
–aSalesforceusernameoftheuserwhosecredentialswillbeusedbytheConfigurator Service
toloadtherequireddatafromtheSalesforceorg;ifleftout,theServicewillusethedefault
usernameregisteredwiththeCloudSense Securitysystemforthecurrentorg
•csSecurity(object,required)
–anobjectcontainingdatarequiredfortheauthentication andauthorization withtheCloudSense
Securitysystem,withthefollowingproperties:
*clientId(string,optional)
·auniqueClientIDreceivedafterthetargetSalesforceorgwassuccessfully provisioned
withtheCSSecuritysystem
·ifleftout,aSalesforceorganization IDandthedefaultuserregisteredfortheorgwillbe
usedinstead
·relatedtothespecificusernameonthetargetorg,providedwhentherequesttoprovi-
siontheorgwasissued;thisusernamehastobelistedinthe‘username’fieldmentioned
above
*certificateName (string,required)
·thenameofthecertificateintheSalesforceCertificateStoreonthecurrentorg,which
containstheprivatekey,usedtosigntherequestsissuedtotheConfigurator Service
Toenableremoterevalidation, theorgadministrator mustaddaJSONsettingcalledRevalidationService ,
withthefollowingproperties:
•revalidateRemotely (Boolean,optional;defaultstofalse)
–declareswhethertheremoterevalidation willbeused,ifpossible(i.e.ifcorrectlyconfigured)
•remoteRevalidationType (string,optional;defaultsto“high-capacity”)
–allowedvalues:“high-capacity”, “transactional”
–declareswhethertheconfiguration retrievalandconversiontoJSONwillbedonebytheremote
Configurator Service(high-capacity), orbytheApexcode(transactional);
–intransactional mode,theApexcodewillitselfconvertthetargetproductconfiguration into
JSON,andwillwaituntiltheServicereturnstherevalidation resultswhichwillthenbepersisted
withinthesameApextransaction. However,thisapproachusesmoreSalesforceresourcesand
isnotrecommended forlargerconfigurations;
–inhigh-capacity mode,allloadingandpersistence tasksaredonebytheConfigurator Service,
whichmaybeasynchronous, andmaynotincludechangesdoneduringthecurrentApextrans-
action
•persistChanges (Boolean,optional;defaultstotrue)
–declareswhethertheConfigurator Servicerevalidation task,inhigh-capacity mode,willpersist
thechangesmadebytherulesexecutedonthetargetproductconfiguration
3.18Accessibilityfeatures
TheConfiguration pageoffersthefollowingaccessibility benefits:
•SemanticHTML
–ARIAsetofattributestobetterdescribetheusageofelementsontheConfiguration pagefor
assistivetechnologies.
•Focuspreservation
–changingthevaluesofattributesandmovingthroughtheapplication willpreservepreviously
focusedelements.
•Keyboardcontrols
–allowstheendusertousetheapplicationwithoutamouse.
3.19IntegrationofProductConfigurationUpgrader
ProductConfiguration UpgraderisusedforthestructuralupgradeofProductConfigurations todesired
ProductDefinitions. StructuralupgradereliesonthestructuraldifferencebetweenConfigurations andDef-
initions.ThestructuraldifferenceisthedifferencebetweenProductConfiguration AttributesandAttribute
DefinitionsoftheProductDefinitionmatchedbythename.Eachaddition,removaloralterationofAttribute
DefinitionsonaProductDefinitionmakesthedefinitionandallofitspreviouslycreatedConfigurations
structurally different.
•AttributesthatarenotmatchedtoanyAttributeDefinitionbynameareremoved
•AttributeDefinitionsthatarenotmatchedtoanyAttributebynamearecreatedasnewAttributeson
theConfiguration
•AttributesthatarematchedtoanAttributeDefinitionbynamearekeptandre-connected tothenew
AttributeDefinition
•Onlyattributetypeisbeingupgraded,otherfieldsonProductConfiguration recordarenotupdated
•MatchedAttributevalueandpriceareretainedunlessthenewAttributeDefinition’s typeisSelect
ListorRadioButton.Ifitis,theAttribute’svalueandpricearedetermined usingthefollowingrules:
–IftherearenoSelectOptionsontheAttributeDefinition,theAttribute’svalueandpriceareset
tonull
–IftheAttribute’svalueisnullandAttributeDefinitionhastheenablenulloptionfieldsettotrue,
theAttribute’svalueandpricearesettonull
–IftheAttribute’svalueisnotnullthenitismatchedtothevalueofSelectOptionsoftheAttribute
Definition.IfthereisnomatchingSelectOptionfortheAttribute’svalue,thedefaultvalueofthe
AttributeDefinitionisused.IfthereisnomatchingSelectOptionfortheAttributeDefinition’s
defaultvalue,theAttribute’svalueandpricearesettonullunlesstheAttributeDefinitionhas
theenablenulloptionfieldsettofalse,inwhichcasetheAttribute’svalueandpricearesetto
thefirstSelectOptionorderedbysequence.
•Attribute’sAttributeFieldsarealsomatchedbythenametoAttributeDefinition’s AttributeFieldDef-
initions
•AttributeFieldsthatarenotmatchedtoanyAttributeFieldDefinitionareremoved
•AttributeFieldDefinitionsthatarenotmatchedtoanyAttributeFieldarecreatedasAttributeFields
ontheAttributewiththeirdefaultvalue
•AttributeFieldsmatchedtoanAttributeFieldDefinitionarekeptandtheirvaluesareretained
UPGRADER WILLNOTUPGRADE ANYTHING THATHASNOTBEENMENTIONED ABOVE
Configurator supportstwodifferentwaysofversioningProductDefinitions, hencetherearetwowaysto
upgradetheConfigurations.
•ThefirstistheupgradeofConfigurations tothecurrentiteration.ThiswillupgradealltheConfigu-
rationswhosestructuraliterationversion(theleftmostnumberintheproduct_definition_itera-
tion__cstringX:X:X)isdifferentfromtheoneontheirProductDefinition(theleftmostnumberinthe
iteration__c stringX:X:X).
•ThesecondwayistoupgradeConfigurations tothecurrentDefinition.Thisassumesthatthereisa
new(current)versionofProductDefinitionwhichislinkedtotheoriginalusingtheProductDefinition
Versionjunctionobject.
UpgradingProductConfigurations isavailableonlyontheApexsideofConfigurator. Bothmethodsfor
upgradecanbecalledfromtheProductConfigurationBulkActions .Method
upgradeConfigurationsToCurrentIteration() andupgradeConfigurationsToCurrentDefinition() both
takealistoftop-levelProductConfiguration Ids.
MethodupgradeConfigurations() willprioritiseupgradetocurrentDefinitionandiftherearenonewver-
sionsoftheDefinition,itwillperformtheupgradetocurrentiterationifpossible.
UpgradetocurrentiterationhasbeenaddedtotheprocessofcloningProductConfigurations using
ProductConfigurationBulkActions bydefault.
CopyConfigurationsActionBuilder nowhastwonewmethods:
•noUpgradeToCurrentIteration() willpreventtheupgradeaftercloningtothecurrentiteration,
whichisenabledbydefault
•upgradeToCurrentDefinition() willenableupgradingtothecurrentDefinition,whichisdisabled
bydefault
ProductConfiguration willbeautomatically upgradedtoitsProductDefinitioncurrentiterationuponloading
it.
Afterfinishingtheupgradeprocess,theUpgraderwillpublishmessages SUBJECT_UPGRADED_TO_CURRENT_-
ITERATIONtogetherwithamapofConfiguration IdstoDefinitionIdsthatwereupgradedtothecurrent
Iteration.Similarly,itwillalsopublishamessage SUBJECT_UPGRADED_TO_CURRENT_DEFINITION together
withamapofconfiguration IdstoDefinitionIdsthatwereupgradedtothecurrentDefinition.
NOTE:IfProductDefinitionwaschangedandnotcompiled,theupgraderwilltakeintoaccount
thelastcompilediterationnumber.Theiterationofthecompileddefinitioncanbefoundinthe
ProductModelData attachment ontheProductDefinition.
3.20Storeconfigurationdeltaforexistingconfigurations
Previously,uponeditingandpersistingexistingconfigurations, theentireconfiguration hierarchytogether
withallofitsattributes,relatedproducts,andalltheirattributeswasserializedandsenttotheserverfor
unpackingandupserting.Now,onlychangedandnewlyaddedconfigurations andattributeswillbesent
inthepersistpayload.
IMPORTANT: Ifthechangesareperformedbydirectlymutatingpropertiesinsidethedatamodel,
nochangeswillberecordedandthereforewillnotbepersistedtothedatabase.
TomanuallyaddaConfiguration wrappertothedeltaobjectuse
CS.SVC.PersistUtilities.addConfigurationToDelta(configurationWrapperReference) ortoman-
uallyaddanAttributewrappertothedeltause
CS.SVC.PersistUtilities.addAttributeToDelta(attributeWrapperReference) .Ifyoudonotwishto
usethedeltapersistence thensetthe
CS.SVC.PersistUtilities.isDeltaTracked flagtofalse.
Sendingonlychangedconfiguration components resultsinsignificantly improvedperformance, especially
forlargeconfiguration hierarchies. Theperformance increaseisinverselyproportional tothenumberof
changedattributesand/orconfigurations withrespecttothesizeoftheentireconfiguration hierarchy.
3.20.1MakestoreConfigurationDeltaaninstancevariable
Configuration deltastoreisalsoconfigurable viacustomsetting,URLparam, delegatemethod,andanin-
stancevariable.Thisensuresre-instantiation foreachnewinitialization andremovesissueswithreusing
thesameIFrameformultipleconfigurations. Bydefault,theconfiguration pagesavesonlychangedcon-
figurationcomponents suchasmutatedattributesandaddedrelatedproductsforexistingconfigurations.
Ifyouwishtoturnthisofforg-wide,addanewcsutil__Json_Settings__c‘StoreConfigSettings’ withthe
property“storeConfigurationDelta” settofalse.ItcanalsobesetpersessionbypassingaURLparam
storeConfigurationDelta settotrueorfalse.Ifacustomdelegateimplementation isused,adelegate
getStoreConfigurationDelta functioncanbeoverridden, whichshouldreturntrueorfalse.
4LayoutsandScreenflows
4.1Layouts
ThereareseveralwaysinwhichthelayoutofaProductDefinitionmaybechanged.Themainfeaturesof
thelayoutmaybechangedtogetherononescreen.Otherfeaturesmaybechangedindividually foreach
attribute(asexplainedinsectionsOtherLayoutFeaturesandScreenFlow).
ThemainlayoutfeaturesofConfigurator maybeaccessedandmodifiedfromtheManageLayoutscreen.
Thiscanbeaccessedusingabuttonontheproductdefinitionobject.Therearefourcolumnsinthetable:
•Configuration Screen
•ScreenSection
•Row
•Column
TheorderinwhichtheAttributesappearcanbechangedbyspecifyingtheRowthattheyappearin.
NOTE:Itmaybeusefultospecifyrownumbersinmultiplesof10,incaseattributeshavetobe
addedin-between.
Theorderofdisplayofrelatedproductsontheparentproductisalsodetermined bytherownumberas-
signedtotheattributedefinitiontypeRelatedProduct,ontheParentProductDefinition.
EachProductDefinitionhastwocolumnsinwhichtheAttributesmaybeplaced.Theyarelabelled0and
1andallowtwoattributestobeplacedonthesamerow.
•’0’representstheleftcolumnintherow
•‘1’representstherightcolumn
NOTE:ARelatedProductAttributetypeshouldonlybeplacedinthe‘0’column.
IftwoormoreAttributessharethesamerowandcolumn(disregardofConfiguration screenandScreen
section),oneofthoseAttributesmaynotappearonthescreen.MakesuretoassociateonlyoneAttribute
perrow/column combination.
IMPORTANT :Theconfiguration pagesofProductDefinitionswillnotbedisplayediftheirat-
tributesarenotassociatedwithaconfiguration screen.
4.1.1LayoutConfigurationscreen
AConfiguration ScreenallowsAttributestobeplacedindifferentScreenSections.Inaddition,creating
morethanoneConfiguration ScreenwillmeanthatsomeAttributeswillappearonadifferentscreen,de-
pendingontheorderingoftheConfiguration Screens.TheorderinwhichConfiguration Screensappearis
setbyenteringanumberintheIndexfield,ontheConfiguration ScreenDetailpage.
AConfiguration ScreeniscreatedusingabuttonintheAuto-Generated Configuration Screensrelatedlist
ontheProductDefinitionpage.Oncethishasbeencreated,ScreenSectionsmaybespecifiedandthe
Attributesareputintothem,andorderedfromthemanagelayoutpage.ScreenSectionsarecreatedfrom
theConfiguration ScreenpageandorderedinthesamewayasaSelectList.
4.1.2Descriptionofthefields
FieldName Description
ProductDefinition NameoftheProductDefinitiontowhichtheScreenisassigned.
Name NameoftheConfiguration Screenthatwillbevisibleatorder
capture,atthetopofthepage.
Index Anumericvaluethatdetermines theorderofConfiguration Screens.
Theindexshouldstartwiththenumber0(zero).
Label UsedforlabellingtheConfiguration Screen.Itsvalue,however,
won’tbeshownontheConfiguration Screenatordercapturetime.
ShowProductConfiguration
headerIfchecked,Configuration Screenwillcontainaheaderwithtext‘New
ProductConfiguration’ displayed.
ShowConfiguration andProduct
NameIfticked,theScreenwillcontaintwoadditionalfields:‘Configuration
Name’,containingtheconfiguration nameand‘Product’,containing
theproductname.
ScreenFlow Lookupfieldusedforassociating Screenflow totheConfiguration
Screen.
Type SelecttheTypeofScreentobeused.Novalueor“Auto”represents
Configuration ScreenscreatedfromtheConfigurator, whileURLand
Visualforce representcustom-made Screens.Custom-made Screens
shouldbeaccompanied byareferencevalue(intheReferencefield).
Reference ForConfiguration Screensthatarenotgeneratedautomatically, a
referenceisrequired(Visualforce pagenameorURL).
NOTE:Youmustenteravalueof0intheIndexfieldofthefirstConfiguration Screenthatyou
wouldliketoappear.Eachsubsequent Configuration ScreenmustbeIndexedusingsequential
integers,i.e.0,1,2…
Adescription ofrelatedlists
FieldName Description
ScreenSections Thissectionwillshowallscreensectionsassignedtothe
Configuration Screen.ToaddanewScreenSection,clicktheNew
ScreenSectionbutton.IntheNamefieldenterthenameofthe
section,andassignanindexusedtodeterminethesectiondisplay
orderwithinthescreen.Theindexforthescreensectionmaystart
with1.
AttributeDefinitions(generated
screen)ThisrelatedlistwouldshowallAttributeDefinitionsassignedtothe
Configuration Screen.
Buttons Acustom-made buttoncanbeaddedtotheConfiguration Screen
(clickNewButton).Thebuttonnamewillbedisplayedtoa
Salesperson atordercapturetime.Whenthebuttonisclicked,itwill
openinanewwindowwiththeURLpagedefinedinthePagefield.
NOTE:OnceaConfiguration ScreenhasbeencreatedforaProductDefinition,allAttributes
withintheDefinitionmustbeaddedtotheConfiguration Screeninordertobeusableduring
productconfiguration.
4.1.3Orderingselectlistsandradiobuttons
TheavailableoptionsinaSelectListareorderedbychoosingthesequenceinwhichtheyappearinthe
drop-down menu.ThisisalteredbygivingavaluetotheSequenceontheSelectOptionDetailscreen.
4.1.4Otherlayoutfeatures
FieldsmaystretchtocoverbothcolumnsinthelayoutbyalteringtheColumnSpanfrom1to2.
TheColumnSpanisfoundunderDisplayInformation, ontheAttributeDefinitionscreen.
NOTE:Columnspan=2appliedontheUserInputAttributewillcentrethatAttribute;itwon’t
stretchitoverbothcolumns.
Fieldsthatcanbefoundontheattributedefinitionpage:
FieldName Description
Configuration Screen NameoftheConfiguration ScreentowhichtheAttributebelongs.
ScreenSection NameoftheScreenSectiontowhichtheAttributebelongs.
Row Therownumberthatdetermines whereanAttributeappears.Good
practiceistoavoidpositioning multipleAttributesinthesame
Row/Column combination.
Column Thenumberthatdetermines whereanAttributeappearswithinthe
row.Canhavethevalue‘0’(Attributeappearsintheleftcolumn)or
‘1’(attributeappearsintherightcolumn).
ColumnSpan Intheconfiguration process,anAttributecanbedisplayedinone
columnorthroughboth.Fordisplayacrossonlyonecolumn,the
defaultvalue‘1’shouldbeleftinthisfield.TospreadanAttribute
acrossbothcolumns,enterthevalue‘2’.
FieldName Description
ColumnStyle UseforentryofHTMLinlinestyle(CSS)thatwillbeappliedonlyto
theTextDisplayAttribute,intheconfiguration process.Example:
font-size:200%; font-family: Georgia; .
TextInputLines Bydefault,anAttributeDefinitionatordercapturetimewillshowthe
UserInputattributeboxinoneline.Anumberenteredinthisfield
willrepresentthenumberoflinesfortheUserInputAttribute
definitionboxatordercapturetime.Thevalueinthisfieldwillbe
applicableonlytotheAttributedefinitiontype:UserInput.
ListColumns UsedforaddingcolumnsofRelatedProductormultiselectlookups
intheformofaCSVlist.
4.2Screenflows
Thereisoftenaneedtoreconfigure aConfiguration onaBasketafteranopportunity hasbeenclosed.
ChangecannotbemadewithintheConfigurator itself,becausetheConfigurator supportsonlytheconfig-
urationoftheproductspartintheSalesprocess.
Configurator allowsthecreationofaScreenFlow,similartotheConfiguration Screen,whichcanbeused
ontheOrderpackage,forsituationslikethisone.
TheScreenFlowshouldcontainonlynon-lineitemattributesforavalidbusinessprocess.
TocreateaScreenFlowwhichwillcontainonlyattributesthatcanbechanged:
1.OpentheScreenFlowtab.Ifitisnotinthelistoftabs,openAllTabsandaddthetabtotheConfig-
uratorapplication.
2.OntheScreenFlowTab,clickNew.
3.In‘Name’field,enterthenamefortheScreenFlow.
4.Inthe‘TemplateReference’field,enterthenameforthetemplatereferenceandsave.TheField
LandingPageReferenceiscurrentlynotinuse.
5.NowaddtheConfiguration Screenbyclicking‘NewConfiguration Screen’buttonintheConfiguration
Screensrelatedlist.
6.SelectaProductDefinition,addanIndexandaLabel,andsave.
NOTE:IndexesonScreenflows shouldstartwitha0.
IfaScreenflow’s Configuration ScreenbeginswithanIndexthatisnot0,thedefaultGeneralInformation
sectionwillbeshownontheScreenFlow’sConfiguration Screen.ThedefaultbehaviouristhattheGeneral
Information sectionwillbehiddenifnoattributesarepresentandtheScreenFlow’sConfiguration Screen
sectionhasanIndexof0.
7.Next,addaScreenSectionbyclickingthe‘NewScreenSection’buttoninScreenSectionsrelatedlist
8.Inthefield‘Name’,enterthenamefortheScreenSection,addanIndexnumberandSave.
NOTE:IndexesonScreenSectionsonScreenFlowsshouldstartwitha0.
9.ThelaststepistoaddAttributesintheSectionbyclickingthe‘NewAttributeScreenSectionAsso-
ciation’button.
Theproductdesignercanoverridetheattribute’sonscreencolumnplacementthroughanassociationScreen
Section<->AttributeDefinitionfortheUXEngineinScreenflows. Withthis,definingwhethertheAttribute
willbedisplayedintheleft(columnplacement0)orright(columnplacement1)columnispossibleaswell.
Screenflows forRelatedProductsarefullysupported.
AsingleAttributecanbeassignedtomultipleScreenSections,whichcanevenbeonthesameScreen.
Combinedwiththeattributedisplaytype‘override’(detailedbelow),thiscanimprovetheUserExperience
bydisplayingthesameinformation onseveralScreenswithoutrequiringtheDesignertocreateadditional
attributes.
4.2.1EnhancedScreenflowselection
AScreenFlowcanbeselectedatruntime.ThiscanbedoneeitherthroughtheDefaultScreenflow, orone
specificallyidentifiedasaURLparameter,butalsothroughmethodsenablingtheautomaticselectionofa
ScreenFlowaccordingtoadefinedsetofrules.
TheserulesapplytotheScreenFlowselectionbothwhencreatinganewConfiguration orwhenediting
anexistingone.TheScreenFlowwillbeselectedbyevaluatingthefollowingfactorsinorder:
•AScreenFlowNamehasbeenprovidedintheURLasaparameter(thisonlyworksforClassicUI)
•TheScreenFlowPredicateevaluatestotrue
•TheScreenFlowissetontheProductConfiguration
•IfnoneoftheaboveidentifiesaScreenFlow,theDefaultScreenFlowisused
InthecasewhentwoDefaultScreenFlow templates(StandardandCustom)areusedforoneProduct
(i.e.StandardforOffergenerationandCustomforcustompageimplementation), thewrongtemplatecan
sometimesbeshownwhenselectingtoedittheProductConfiguration ontheOffer.Toworkaroundthis,
edittheOffer’sconfiguration, andthenedittheURLbyadding&template=cscfga__StandardOnlineTem-
plateattheend,andclickingEnter.Thisworkaround onlyappliestoclassic.
ScreenFlowNameprovidedintheURLasaparameter
WhentheScreenFlowName URLparameterisprovided,thisScreenFlowwillbeusedforconfiguration:
Example:
PartialURL:
/apex/ConfigureProduct?configId=a0Yi0000002Ql7YEAS&retURL=
%2Fa0Wi0000006pGL6EAM&ScreenFlowName=LockAttributes
NotethattheScreenFlowisdefinedaftertheparameter‘ScreenFlowName’ as‘LockAttributes’.
Ifthereisno‘ScreenFlowName’ parameterinURL,Screenflows definedonproductdefinitionwillbechecked
forpredicates.
IMPORTANT :ThisisnotsupportedforSalesforceLightningasitstructuresURLsdifferently.
ScreenFlowPredicateevaluatestotrue
ThePredicateontheScreenflow objectfieldisalookuptoaPredicatethatwillbeevaluatedfortrueor
false,andbasedontheresult,thatScreenFlowwillbechosen.
Foragivensituation,onlyoneScreenFlowshouldbeidentifiedbyaPredicate.Ifatruntimemorethanone
ScreenFlowPredicateevaluatestotrue,anerrormessagewillberaisedintheconfiguration process.
AllScreenFlowsassociatedwiththeProductDefinitionwillbeevaluatedinthisfashion;ScreenFlowswith
nopredicateareignoredforthisstep.
OnlyonePredicateatatimeshouldevaluatetruewhenaPredicateisusedforScreenflow selectionofthe
RelatedProduct.
IfallPredicatesevaluatetofalse,theScreenflow definedontheProductConfiguration willbeused.
ScreenFlowisdefinedonProductConfiguration
AScreenflowcanbesetontheProductConfiguration (shouldbeusedonlyforeditinganexistingProduct
Configuration).
IfnoScreenFlowisdefined,thenthedefaultScreenFlowisused.
DefaultScreenFlow
ThedefaultScreenFlowisidentifiedontheProductDefinitionpageandisusedifnootherScreenFlow
hasbeenidentified.
NOTE:TheScreenFlowreferencecanbeusedinCalculationAttributesandPredicates {$Screen-
Flow}.
Attributeoverride
TheAttributeoverrideisafunctionality thatallowstheProductDesignertospecifydifferentvisualization
ofattributes,dependingontheScreenFlowused.Withthisability,theUsercanalterthepresentation of
attributesaccordingtothefollowingtable:
AttributeTypeOverrideAttributeType
Calculation DisplayValue
Checkbox DisplayValue
Date DisplayValue
Lookup DisplayValue
MultiselectList--None--
AttributeTypeOverrideAttributeType
RelatedProduct--None--
SelectList DisplayValue,RadioButton
TextDisplay --None--
UserInput DisplayValue
RadioButton DisplayValue,SelectList
DisplayValue--None--
TheOverridetypeisdefinedoneachAttributeScreenSectionAssociation page.
PossibleselectoptionsontheOverrideAttributeTypeare:--None--,DisplayValue,RadioButtonand
SelectList.Incasethatanunsupported typeconversionisselected,theUserwillgetanerrorwhensaving
theAttributeScreenSectionAssociation. TheDefaultvalueinanOverrideAttributeTypefieldis“--None-
-”.
WhentheUseriscreating/editing ProductConfiguration ontheScreenFlow,hewillseeattributesdisplayed
accordingtothesettingforthatAttributeScreenSectionAssociation. Onasinglescreen,asingleattribute
canbeconvertedtoonlyoneoftheoptions.
ConvertedAttributescanbetargetedwithactionsandcanbeincludedinformulas,sameasthosewithout
anoverride.
AttributeLocking
Attributelockingisusedtomakeanattributeinaccessible toboththeUseron-screenandtoallrulesand
actionstargetingthelockedattribute.Allactiontargetingtheselectedattributewillbe“silently”ignored.
ToaUser,alockedAttributewillbegreyedout(disabled)onthescreen.
AttributelockingissetontheAttributeScreenSectionAssociation foreveryScreenFlowindividually. A
tickedcheckboxwilllocktheAttributeinthisScreenFlow,untickingitwillunlocktheAttributefromthis
ScreenFlow.ThedefaultvaluefortheLockedAttributefieldisfalse(unticked).
Also,whenlocked,itisnotpossibletosetavalueusingthebrowserconsoleandcommand
CS.setAttribute(‘Attribute_A_0’ , ‘Option_A’);
Configuration Locking
Configuration lockingisusedtopreventactionsthattargetproductconfigurations frombeingexecuted.
ExamplesareactionsthatsetaContractTerm,ContractTermPeriod,BillingFrequency, Recurrence Fre-
quency,SetProductFamily,etc.Configuration lockingissetforeachScreenFlowseparatelyontheScreen
Flowdefinition.
Configuration, bydefault,onallscreensissettounlocked(LockConfiguration unchecked). TheDebug
Logwillshowthatactionwasignoredduetoconfiguration locking.TheUserwillnolongerbeabletoset
configuration valuesusingthebrowserconsoleviacommands.
RelatedProductsandScreenFlowoverride/locking ofattributes
SpecialattentionisneededwhenusingRelatedProductsinConfigurations thathaveScreenflows, thatuse
overriding.AScreenFlowNameisaparameterthatwillalsobeusedinrelatedproductswhenwetryto
configuretheirattributes.Tomakelockingandoverridingofattributeswork,thesameScreenFlowname
mustbeonanadded,relatedProductDefinition,andtheAttributeScreenSectionAssociation needstobe
addedtoeachAttributeDefinition.
RelatedProductsattributesthemselves cannotbeoverridden, buttheirAttributescan.Keepthisinmind
whenmakingproductdefinitions.
Customisation oftheBasketSummarypage
Ifnecessary,thedefaultBasketSummarypagecanbereplacedwithacustompage.
Todoso,thefollowingshouldbecreated:
•acustomVisualforce page
•acustomController
AcustomVisualforce pagecanbemadebasedontheoriginalBasketDetailPage,ConfigurationBasket-
Detail,asithasbeenexposed.
Thenewpagecanuseallmethodsintheexistingcontroller ProductBasketAngController ,oracompletely
newcontrollercanbecreatedtooverridetheexistingmethodsfromtheProductBasketAngController .
ThisisthelistofGlobalpropertieswhichcanbeoverriddenand/orcalledfromtheProductBasketAngCon-
trollerclass:
•static final String ADDITIONAL_BASKET_RESOURCES_NS
–Containsthevalueoftheadditionalbasketnamespace name
•static Boolean displayTCVColumn
•static Boolean displayRecurringInvoiceColumn
•static Boolean showRateLineItemsInSeparateColumn
•static Boolean showListPriceAndDiscountAmount
•static String packagePrefix
–Returnsthepackageprefixforcurrentcontext
•List<ConfigWrapper> allBasketItems
–Returnsconfiguration wrappersforitemsinthecurrentcontainer
•Decimal grandTotal
–Calculatesandreturnsthegrandtotalpriceforthecurrentcontainer
•transient csutil.CustomResource[] additionalBasketCsutilResources
–Storesallloadedcustomresourcesvalidforthecurrentnamespace
•ProductBasketAngController(ApexPages.StandardController c)
–Constructor signaturefortheProductBasketAngController class
•String getBasketJson()
–ReturnsserializedcurrentcontainersObjectrecord
•String getAllBasketItemsJson()
–ReturnsserializedConfigWrapper itemsforProductConfigurations insidethecurrentcontainer
•static List<ConfigWrapper> loadAssociationGroup(
String parentConfigId,
String associationName,
String groupName
)
–Loadsassociation group’sconfiguration databypassingparentProductConfiguration’s id,Re-
latedProduct’sattributenameandRelatedProduct’sname
•static String copyConfigurations(Id[] configIds, Integer copiesCount)
–Clonestargetconfigurations byinvokingcloneasbatch
•static String deleteConfigurations(Id[] configIds)
–Deletestargetconfigurations anditschildobjectsbyinvokingdeleteasbatch
•static String getBasketData(String basketId)
–BuildsConfigContainerWrapper fortargetcontainerandreturnstheserializedbuiltdata
ProductBasketAngController.ConfigWrapper :
•Globalproperties:
–Integer rowNumber
*Product_Configuration__c config
*List<Attribute__c> attributeList
*List<ChargeWrapper> chargeList
*Decimal recurringCharge
*Decimal oneOffCharge
*Decimal unitPrice
*Decimal grandTotal
*Decimal quantity
*String runtimeVersion
*Boolean isPackage
*Id packageId
*List<AssociationGroup> groupedAssociations
*List<PackageSlot> packageSlots
•ConfigWrapper(Product_Configuration__c config)
•ConfigWrapper(Product_Configuration__c config, ConfigWrapper parentCw)
•ConfigWrapper(
Product_Configuration__c config,
ConfigWrapper parentCw,
Map<Id, List<Available_Product_Option__c>> productOptionsByAttrDefId
)
–Constructor signaturesfortheConfigWrapper class
•void addGroupedAssociation(AssociationGroup groupedAssoc)
–Addsagroupassociation totheproperties
•void addRelatedConfig(Product_Configuration__c relatedConfig)
–AddsattributesfromrelatedconfigtotheattributeList property
–Addschargesfromtheproductconfiguration tochargeListproperty
•virtual void addPackageSlotConfig(ConfigWrapper packageSlotConfig)
–Addstheconfiguration wrappertoapackageslotdefinedbythepackage_slot__c field
•void calculateAll()
–Eagerlypre-calculateallprices
•Decimal getFirstBillingAmount()
–Calculatesandreturnsthefirstbillingamountbymultiplyingthequantitybythesumofrecurring
andone-offprices
•Decimal getRecurringFactor()
–Returnsthenumberofrecurrenceperiods
•Decimal calculateContractTermValue(Decimal oneOffCharge, Decimal recurringCharge)
–Calculatesthecontracttermprice
•Decimal getTotalContractValue()
–Returnsthevalueofthetotal_contract_value__c field
•Decimal getTotalPrice()
–Returnsthevalueofthetotal_price__c field
•Id getConfigurationId()
–Returnstheconfiguration id
•Boolean getIsMain()
–Returnstrueiftheproductconfiguration isonrootlevel
•String getConfigStatus()
–Returnsthevalueoftheconfiguration_status__c field
•String getDescription()
–Returnsthevalueofthedescription__c field
•Decimal getFirstInvoiceValue()
–Calculatesandreturnsthefirstinvoicevaluebysummingrecurringandone-offcharge
•String getRecurringCostFrequency()
–Returnsthefrequencynameforthecurrentlysetrecurrencefrequencyfield
•String getRecurringBillingFrequency()
–Returnsthefrequencynameforthecurrentlysetbillingfrequencyfield
•Decimal getRecurringBillingCharge()
–Calculatesandreturnstherecurringbillingcharge
ProductBasketAngController.AssociationGroup :
•Globalproperties(noglobalmethods):
–String associationName
–Decimal sequence
–String groupName
–Integer size
–Id parentConfigId
–Decimal totalUnitPrice
–Decimal totalOneOffCharge
–Decimal totalRecurringCharge
–Decimal totalContractValue
–Decimal totalPrice
ProductBasketAngController.PackageSlot (noglobalmethods):
•Globalproperties:
–Attribute__c packageSlotAttribute
–String name
–List<ConfigWrapper> packageConfigurations
–Decimal sequence
–List<Available_Product_Option__c> availableProductOptions
Ifyouaccessthecustomised ProductBasketSummarypagedirectly
(i.e./apex/CustomBasketDetails?id=a0X00000000123 )andnotbysettingtheViewactionoftheProduct
Basketobject,thesemethodsmustbeoverriddeninthecustomcontroller,otherwiseupdatingthequantity,
deletingaConfiguration orupdatingDirtyConfigurations willredirecttotheProductBasketSummarypage
fromtheConfigurator package.
TomakeyourCustomBasketDetailpagethedefaultpageforeveryProductBasket,gototheCustom
ObjectsetuppagefortheProductBasketobject:
•inSalesforceClassic:Setup>Create>Objects>ProductBasket
•inSalesforceLightning:Setup>ObjectManager>ProductBasket
AfteropeningtheProductBasketobject’ssetuppage,changetheViewactionin‘Buttons,LinksandAc-
tions’relatedlisttopointtoyournewpage.
IfyouareusingthecustompagesandneedtouseaDatePickerfordateselectiononanyelementonthe
page,pleaseensurethatthecustompageisboundtoSalesForceAPIversion28orless.
VisualforcepagesinConfigurator namespace willnowloadnecessaryJavaScriptlibrariestosupportLight-
ningComponents forVisualforce.
Thefollowingpageshavebeenexpandedwiththisfeature:
•Configuration
•ConfigurationBasketDetailAng
•ConfigurationLE
4.3Baskets
ABasketrepresentsaunitofsale,whichcancontainoneormultipleProductConfigurations, eachina
quantityofoneormore.Theadvantages areoutlinedbelow:
•CanberelatedtoOpportunities ortootherObjectstowardswhichalookuprelationship hasbeen
created.
•Originally,Basketsweredesignedtosupportweb-shopscenarioswheretheConfigurator’s User
Interfaceisnotdirectlyexposed.Basketsarethepreferredwayofencapsulating asale.
•TheBasketSummarypage’scapacityismuchhigherandisdefinedbythecapabilities oftheUser’s
browser.ItwillloadportionsoftheBasketondemand.
•Aflatorhierarchical representation ofConfigurations issupportedintheBasket.Relatedproducts
andtheirlineitemscanbegroupedbynameandinitiallypresentedasasingleline,whichcanlater
beexpandedtorevealmoredetail.
Theterm“Standalone Basket”referstoaBasketcreatedonanyobjecttowardswhichalookuprelationship
hasbeencreated.Whenthelookuprelationship hasbeenaddedtotheobject,thebasketrelatedlisthas
tobeaddedtothelayouttobeabletocreateabasketfromthatobject.
4.3.1ProductBasketDetailPage
TheProductBasketdetailpageconsistsoftwosections:DetailandConfigured Productssection.
•Detailsectioncontainsgeneralinformation abouttheBasketanditsConfigurations (i.e.theBasket’s
name,Opportunity, orAccountitbelongsto,TotalPrice,TotalContractValue).
•Configured ProductsectioncontainsallConfigurations withintheBasketandcanbecustomised by
usingthecustomsettings(pleaserefertotheCustomSettingssection).
TheBasketDetailpagehasCopy,EditandDeleteiconsintheconfiguredproductssection.
TheTotalPriceontheDetailsectionshowsasumofallnon-recurring chargesacrossallProductConfigu-
rationswithintheBasket.
TheTotalContractValueontheDetailsectionshowsasumofallConfigurations totalcontractvalue:the
sumofrecurringchargesagainstthecontracttermperiodwithallnon-recurring chargesagainstallCon-
figurationsintheBasket.
TheTotalContractValueontheConfigured ProductssectionshowsthetotalcontractvalueforeachCon-
figuration.
TheButtonNewProductConfiguration isusedforaddingadditionalConfigurations totheexistingBasket.
TheButtonDeleteselectionisusedtodeletemultipleConfigurations fromtheBasket.Thisbuttonshould
beusedinconjunction withthecheckboxontheleft.
TheGrandTotalontheConfigured ProductssectionshowsasumofallTotalContractValues.
4.4WorkingwithBaskets
Themainfeaturesare:
•CopyanddeleteiconsonindividualConfigurations willnotdirectlyexecutetheactionbutwillinstead
startbatchjobsthatwilldosointhebackground.
•Supportformassoperations
•EditingProductConfiguration’s Quantityisavailable
•Atthistime,itisonlypossibletocopyaConfiguration withinthesameBasketorwithinthesame
RelatedProductgroup
•WhencopyingaConfiguration, theUserwillhavetheopportunity tospecifythenumberofcopiesto
becreated
•DeletingaBasketisnotpossibleiftheBasketcontainsanyProductConfigurations
PleasenotethataBasketstillneedstohavea‘parent’object(i.e.Opportunity orAccount)–itcannotbe
createdwithoutone.OnceaBasketiscreated,itcanbeeditedordeleted,andconfiguredproductswithin
thatbasketcanbeeditedordeletedaswell.
4.4.1EditBasket
WhenaBasketiseditedusingtheEditbutton,itisactuallybeingrenamed.
WhentheEditbuttonisclicked,theUserwillseeascreenonwhichtheycanonlyrenametheBasket,and
saveachange,orcanceltheaction.
4.4.2DeleteBasket
ABasketcanalsobedeletedifnecessary.
IMPORTANT :Thebasketcanonlybedeletedifithasnoconfigurations associatedwithit.
4.4.3MassoperationsonConfigurations
EachConfiguration linehasacheckbox,whichallowsittobeselectedformassoperations. Currently,only
massdeleteissupported.
ThecheckboxintheheaderrowallowstheUsertoselectandunselectallConfigurations intheBasket.
Thecheckboxontop-levelConfigurations willalsoselectallrelatedconfigurations.
InlargelistsofRelatedProducts,theUsercanselectarangebyun/selecting thefirstConfiguration inthe
rangeandthenun/selecting thelastconfiguration intherangewhileholdingtheSHIFTkeyonthekeyboard.
ThiswillonlyworkifboththefirstandlastConfigurations intherangeareinthesameinitialselectionstate.
MassdeletingConfigurations
OnceasetofConfigurations isselected,theUsercanclickontheDeleteselectionbuttonintheheader.This
willopenaconfirmation dialog,andapositiveresponsewillproduceamessagestatingtheIdofthebatch
jobthatwillexecutethedelete.ThoughtheUserInterfacewillimmediately removeselectedconfigurations,
theywillnotberemovedfromthedatabaseuntilthejobisfinished.ThisfactbecomesevidentiftheBasket
Summarypageisreloadedbeforethebatchjobfinishes–thedeletedConfiguration willappearinthelist.
4.5ProductConfiguration
TheProductConfiguration isasetofattributeswithpropertiessetduringBasketorOfferconfiguration
process(value,price,etc.).OneProductConfiguration canholdlineitemsandnon-lineitems,andcanbe
createdfromoneProductDefinition.AProductConfiguration, uponthefinishedconfiguration process,
shouldbeassociatedwithaBasket.OneBasketcanholdmanyProductConfigurations thatoriginated
fromvariousProductDefinitions.
BestpracticeistoavoidthecreationoftoomanycustomfieldsontheProductConfiguration sObject.
Instead,createacustomsObjectwithallthenecessaryfieldsandassociatethiscustomobjectwiththe
ProductConfiguration viaalookuprelationship. Thispracticeprovidesasurewaytoavoidanypossible
limithits.Pleasenotethatthereisnodefinitenumberoffieldsthatcanbecreatedandusedbeforehitting
thelimits,asformulafieldstakeupmorequerycharactersthanfieldtypes.
ProductBasketsareaplaceholder forProductConfigurations withinthestandardConfigurator UserInter-
face.
NOTE:EveryAttributehasanassociation toitsownProductConfiguration, buttheAttribute
recorditselfstoresinformation likeValue,DisplayValue,Price,DiscountType…Attributesalso
storeinformation abouttwooftheirUIproperties,ReadOnlyandRequired.Forexample:ifan
AttributewasmandatoryonSaveoftheProductConfiguration, thenthe‘IsRequired’checkbox
willbeticked.
4.5.1LightningUIsupport
InordertousetheConfigurator LightningUI,itisnecessaryto:
1.EnableLightningExperience ontheorg
2.SwitchtotheLightningUI
TheConfigurator UIwillautomatically adaptitsUItothecurrentSalesforceUI-ClassicorLightning.There
isalsoanoptiontoforceLightningUI.Formore,seetheCustomsettingssection.
Fromthefunctionalaspect,therearenochangesbetweenusingtheClassicUIandLightningUIforcon-
figuringproducts.ItispossibletocreatetheProductConfiguration intheClassicUIandtheneditthesame
Configuration withtheLightningUI,andviceversa.
NOTE:SwitchingbetweenLightningandClassicinthesamebrowsercanresultinunexpected
behaviour. LightningUIdoesnotintroduceanychangestotheexistingfunctionality, butit
doesbringimprovements inUserExperience areasuchas:fewerclicks,betterusageofscreen
resources,toggleableScreenSections,SelectListsandSelectListLookupsusesameiconsfor
dropdownlists…
Severaltypesofnotification messagesareaddedespeciallyfortheLightningmode,asshowninthefol-
lowingimage(Success,Info,Warning,Error):
MessagescanbeaddedandremovedviatheCS.UIAPIobjectNotificationMessages
CS.UI.NotificationMessages.add(messageText, options)
CS.UI.NotificationMessages.remove(messageText, options)
Theparameters are:
•@messageText -String.MessagetexttobedisplayedinUI.
•@options-JSONobjectcontaining:
–@messageType Optional.String.Messagetype(INFO,WARNING, SUCCESS,ERROR)
–@configRef Optional.String.Ifset,willaddamessagetoaspecifiedconfiguration.
–@updateUI Optional.Boolean.Iftrue,willforceanimmediateUIupdate.
NOTE:CustomcompileofProductDefinitionsmightthrowanexceptionifaLightningtemplate
forthecustomScreenflows doesnotexist.IfaProductisnotmeanttobeusedontheLightning
UI,thenthisexceptioncanbeignored.IfaProductismeanttobeusedontheLightningUI,then
thetemplatementionedintheexceptionshouldbeprovided.
4.5.2ChunkedSavingandLoadingofProductconfiguration
Configuration storagecannowsplitthepayloadsenttotheserverbasedonthe‘Configurator optionStore
PayloadCutoffSize’customsetting.Thevalueenteredintothiscustomsettingfieldwilldeterminethe
maximumsizeofthepayload.Ifleftemptyorsetto0,thenewfunctionality willbeinactiveanditwillstill
saveconfigurations usingtheusualmechanism.
TheSalesforcelimitforthepayloadsizeis1MBandverylargeConfigurations wouldsimplybeunsaveable
iftheyexceededit.LargeConfiguration willbesplitintochunksthatareunderthesetlimit.
Thisistoworkaroundtheissuewhichoccurswhenattempting topersistConfigurations withalotof
Attributesand/orrelatedConfigurations, whichcanresultina‘Visualforce RemotingException:Inputtoo
longduetopayloadreachingmorethan1,000,000characters’errorintheconsole.Thisistoavoidthenow
4millioncharacterslimitimposedbySalesforceforremoteactionpayloadsizeandavoidhittingtheCPU
limits.
Ifchunkedsavingisenabled,apercentage ofthedataloadedwillbeshownwhilesavingproducts.
Settinguptheparameters
Whensettingthepayloadcutoffsizethere’safewthingstokeepinmind.
ThesizeofthisparameterdependsheavilyonthetypeofConfigurations beingstoredandisputinoptions
toenableadjustment whennecessary.
Theparameterdefinesthelengthofthepayloadwhichisthesumofalldatabeingsenttotheserver
(Configuration, Attributes,AttributeFields,additionaldatasuchasPackages,Basketdata,linkedobjectId
anddeletedConfigurations).
Donotsetthevaluetoolow(minimumrecommended value=500,000),asitmightnotbeenoughfora
singleConfiguration tobestored.
ThechunkingisdoneinsuchawaythataConfiguration hastobetransferredasawhole;incasetheStore
PayloadCutoffSizeissettoavaluetoosmalltoachievesuchawarning,amessagewillappearatthetop
oftheConfiguration instructingtheUsertoincreasetheCutoffsizeandrefreshthepage.
Itisrecommended tostartwithavalueofaround900,000.Configurations thathaveatotalpayloadsize
lowerthanthelimitsetwillbeprocessedasasingletransaction (nochunkingwilloccur).
Whenloadingtheconfiguration theReadPayloadProperties customsettingmightneedtobeset.This
settingisaJSONsetting.PropertiesthatcanbesetarechunkLimitandcutoffSize.
PropertycutoffSize,ifset,overridesthevaluesetinthePayloadCutoffSizeforthepurposesofloading
Configurations only.
ThepropertychunkLimitdetermines howmanyConfigurations areattemptedtobeprocessedinasingle
passthrough-ifsettoahighernumber,itmayleadtoaheapsizelimit(depending onConfigurations
loaded);ifsettoalowernumber,itwillslowdowntheloadingprocess.ThedefaultvalueforchunkLimitis
90.Ifchunkedloadingisenabled,apercentage ofthedataloadedwillbeshownwhileloadingproducts.
Example:
4.5.3LoadingofProductconfigurationsthatutilizealargenumberofdifferentProductDefini-
tions
Thisadditionalsettingwasintroducedtostopheapsizeissueswhenloadingproductconfigurations that
utilizealargenumberofdifferentProductDefinitionsinasingletransaction. Ifmorethan5differentdef-
initionsareused,afallbackVFremotingloadwillbeused.Thiscanbeconfiguredtoahigheroralower
numberofproductdefinitionmodelsloaded.Toconfigurethis,createaCSUTILJSONcustomsettingnamed
MaxProductModelLoadCount withthevaluesettothenumberofdifferentproductdefinitionsthatcanbe
loadedinasingletransaction.
4.5.4CreatingaProductandaddingittothebasket
BeforecreatingtheConfiguration, theProductCategoryandallProductDefinitionsmustbemarkedas
ActivebycheckingtherelevantboxontheProductCategoryandProductDefinitionDetailwindow.
TocreatetheConfiguration:
1.SelectanOpportunity fromtheOpportunities tab
2.ClicktheNewProductBasketbuttonandselecttheProductDefinitiontobetested
3.Setthevaluesoftheattributes.Therulesthathavebeencreatedmaybetestedandthelayoutof
theProductmaybeverified.ThiscanalsobedonefromanyobjecttheProductBasketobjectis
associatedwithviaalookuprelationship (forexample:AccountObject).
4.6CreatinganewProductConfiguration
TheButtonNewProductConfiguration isusedforaddingadditionalconfiguration toalreadycreatedbasket.
Whenpressed,userisredirectedtotheordercapturescreenwherehe/shecanaddadditionalconfigura-
tionstothesamebasket.Whennewconfiguration isaddedallamounts(includingTotalPriceonbasket
itself)willbeupdated.
4.7Editingconfiguredproducts
OnceaConfiguration hasbeenadded,itcanbeedited,usingtheEditlinknexttoitsname.
WhenEditlinkisclicked,thescreenwillbeswitchedbacktotheConfiguration screenwheredetailscan
beedited.Changesonconfiguredproductswillbevisibleimmediately.
4.7.1Editingchildconfigurations
Duringtheconfiguration process,childproductscanbeadded,editedandcloned.
OnceachildConfiguration isaddedtotherootconfiguration, itcanbeedited.
ClickingonEditontheparentconfiguration willtaketheUsertothechildConfiguration screen.
ChangeswillbesavediffollowedwithaclickonContinue,whereasclickingonCancelwouldresultonly
withareturntotherootConfiguration Screen.
4.8DeletingConfiguredProducts
Ifnecessary,Configured ProductscanbedeletedusingtheDeleteiconnexttotheConfiguration name.
Oncedeleted,theBasketwilldisplaytheupdatedTotalPriceandGrandTotal
4.8.1DeletingchildConfigurations
OnceachildConfiguration isaddedtotherootConfiguration, itcanbedeleted.
ClickingonDeletewillimmediately deletethechildConfiguration Screen,withoutswitchingthefocusfrom
therootConfiguration Screen.
ThedeletedchildConfiguration willbedeletedfully:
•Immediately afterclickingDelifnoneoftheconfigurations aresavedyet
•OnlyifthedeletionispersistedontherootConfiguration (clickingDelisfollowedbyclickingFinish).
DeletionoftheRelatedProductConfigurations fromtheProductConfiguration detailpageshouldbeavoided.
Toensuredataconsistency, RelatedProductConfigurations shouldbedeletedfromtheConfiguration
Screen.
4.9EditingthequantityofConfiguredProducts
ThequantityofconfiguredproductscanbeeditedbyclickingtheEditlink(oriconifonBasketorOfferdetail
page)underQuantity:
Formoreinformation, pleaserefertothesectionWorkingwithBaskets.
Configured Productswillobtainchangedamountsimmediately aftersaving,whiletheTotalPricewillshow
changeinamountonlyafterreloadingthebasketdetailpage.TheQuantityeditcanberestrictedusing
validationrules.
4.9.1EditingthequantityofChildConfiguration
The‘Quantity’columnintheRelatedProductlistisusedwheneditingaProductConfiguration. Itmakes
itpossibletochangeachildconfiguration quantityontheparent’sConfiguration screen.Thischanges
thequantityfieldvalueonthechildProductConfigurations aswellaspricingontheBaskettomatchthe
quantitysetbytheUser.
ForRelatedProductattributeswheretheMaxfieldissetto1,theQuantityisalways1andunchangeable.
OncetheMaximumnumberofrelatedproductshasbeenreached,thecopybuttonwillnolongerbevisible
intheUI.
Thereisalsoanoptiontodisablethequantityfieldontheattributelevel,refertoAttributedefinitionde-
scriptionofRelatedproductattribute.
NOTE:RelatedProductConfigurations themselves cancontainLineItemAttributes.Thesewill
bereflectedontheoveralllineitemlistforthetop-levelparentproduct.
IMPORTANT :WhenConfigurator willbeusedwithO&S,usageofthequantityfieldshouldbe
avoided.
4.10Cloningproductconfigurations
TheUsercanalsocopyindividualProductConfigurations byclickingonthecopyicon.
Configured productswillobtainchangedamountsimmediately aftersaving,whiletheTotalPricewillshow
achangeinamountonlyafterreloadingtheBasketDetailpage.
CopyofRelatedProductsfromtheConfiguration relatedlistisnotsupported.
4.10.1CloningchildConfigurations
WhencloningaRelatedProduct,theUser’sfocusstaysontherootConfiguration Screenandthecloned
configuration issimplyaddedtotherelatedproductsrelatedlist.
Goodtoknow:Ruleswillbeexecutedafterthecopyoperationisfinished.WhenusingtheAPIcall-rules
willnotbeexecuted.TheProductDeveloperwillhavetopayattentiontocalltheruleexecutionifandwhen
neededwhenusingtheJSAPItodothecloning.
Anexampleofcopyingarelatedproduct(‘Related1_0’ )10timesintheUXengine:
CS.Service.copyRelatedProduct('Related1_0', 10);
Anexampleofruleexecution:
CS.Rules.evaluateAllRules();
4.10.2PreservingaddedRelatedProductwhenConfigurationeditiscancelled
WhenaProductConfiguration editiscancelledallRelatedProductsaddedviaAPIcallwouldberemoved.
TheaddRelatedProduct APIisextendedwithanadditionalparametertomanagewhethertheaddedRe-
latedProductisremovedorpreservedincaseofConfiguration editcancellation. Followingisanexample
ofanaddRelatedProduct APIcallwiththepreserveOnCancel optionenabled:
CS.Service.addRelatedProduct({ anchorRef: 'My_Related_Product_0',
productId: 'a0f0N00000Pe8tyQAB', preserveOnCancel: true });
4.10.3DynamicQueryExclusionfields
Thissection’sinformation isapplicableto:
•CloningProductConfigurations
•CloningchildConfigurations
WhencloningsObjectrecords,Configurator usesdynamicqueriestofetchdatainordertoensureallthe
datafromthesObjectrecordsiscorrectlyduplicated. Sometimes thelargevolumesofcustomfieldsthatare
addedtoConfigurator’s objectscanresultinthedynamicqueriesbeingtoobigfortheSalesforceplatform
toexecute.Theerrorthrownbytheplatformisasfollows:
‘Queryiseitherselectingtoomanyfieldsorthefilterconditionsaretoocomplicated.’
Tomitigateagainstthiserror,theConfigurator nowprovidesawaytoexcludefieldsfromthecloningop-
eration-theFieldsExclusionSettingspage.GotoSetup|AppSetup|Develop|Visualforce Pages,open
DynamicQueryFieldsExclusion ,andclickonPreview.
NOTE:FieldsExclusionSettingspageprovidesaccessonlytocustom,non-formula andnon-
Configurator fields.
Thepageletsyouselectthefieldsthatdonotneedtoparticipateinthecloning.Onceyouhaveselected
thefields,youcansaveyourselectionbyclickingthe‘Save’button.TheselectionwillbesavedasaJSON
Customsettingincsutil.TheexampleJSONfilewouldlooklikethis:
{
"type":"Product_Configuration__c" ,
"excludedFields" :[
"Custom_Field_011__c" ,
"Custom_Field_012__c" ,
"Custom_Field_013__c" ,
"Custom_Field_014__c" ,
"Custom_Field_015__c" ,
"Custom_Field_016__c" ,
"Custom_Field_017__c" ,
"Custom_Field_018__c" ,
"Custom_Field_019__c"
]
}
Someconsiderations regardingDynamicqueryfieldsexclusionfunctionality
Therearesomerestrictionstokeepinmind:
FornowonlyProductConfiguration sObjectfieldscanbeexcludedviatheFieldsExclusionSettingspage.
However,iftheJSONsettingforsomeothersObjectiscreatedmanually,theexclusionofthesefieldswill
beappliedduringcloning.
Thereiscurrentlynotabprovidedforthispage.ToaccesstheFieldsExclusionSettingspage,navigateto
theVisualforce pagessectionintheorg’sSetupandpreviewitfromthere,orenterthelinkmanuallyinthe
addressbar:
https://.visual.force.com/apex/cscfga __DynamicQueryFieldsExclusion
4.11Batchjobs
TosupportlargesetsofRelatedProducts,manyoperationsarenolongerdonedirectlybutinbatchjobs.
BatchjobsareexecutedbytheplatformwithalowerprioritythanUserrequestsandtherearenoguaran-
teesofwhenabatchjobwillbescheduledandhowfastitwillrun.Atthisstage,theUserInterfacedoes
notfullysupportmonitoringbatchjobsanddoesnotattempttoshowthestateofBasketsafterbatchjobs
finish.FuturereleaseswillprovideabetterUserExperience inthisarea.Asbatchjobsprogresscopying
anddeletingConfigurations fromtheBasket,someinformation maybecomeinaccurate.
Toremedythis,eachjobwillstartanotherjobafteritsfinishthatwillrevalidateaffectedConfigurations
andthatwillbefollowedbyanotherconfiguration thatwillaggregateallcalculatedtotalsfromthedeepest
levelsoftheproductstructuresuptothebasket.Onlyafterallbatchjobsfinish,andallConfigurations in
theBasketareeitherValidorInvalid,cantheinformation beconsidered uptodate.Thatis,untilthenext
change.
Avisualindicatorcomponent ontheProductBasketdetailpagesshowsstatusesofassociatedasyn-
chronoustasks.
•TheindicatorshowstaskswhicharecurrentlybeingrunforaProductBasket,orwhenanOfferis
beingadded,andthenumberoftaskswhicharewaitingtobeexecuted.
•Theindicatorshowsthetaskscurrentlyinprogressbyshowingabar.Hoveringthemouseoverthe
taskbringsupatooltipthatshowsthelastprogressmessageandthepercentage ofthejobbeing
done.
•IfdebugorinfologginghasbeenenabledinConfigurator Options,thetooltipwillshowthetask’s
classname.TheindicatorErrorsareshowninalistattheendofthetooltip,limitedtothelast10
errors.
Thequeuedtasksectionshowsthenumberoftaskswaitingtobeexecuted.Hoveringthemousepointer
overthissectionwillbringupthelistoftaskswaitingforexecution.
Runtimecharacteristics:
•Uptothreetaskscanberuninparallel.Whennewtasksareaddedtothequeue,theirexecutionwill
bepostponed.
•Bydefault,ifmultipletasksarescheduled,tasksarebeingrunas“firstcome,firstserved”.
•OnlyonetaskperProductBasketcanberunatthesametime.Taskprioritiesareinthefollowing
order:“CopyConfigurations”, “DeleteConfigurations”, “Revalidate Configurations”, and“Aggregate
Prices”.Tasksofthesametypearescheduledas“firstcome,firstserved”.
•Theenginewilldecidewhichtypeofasynchronous jobisthemostsuitableforthetask,sosomemay
beexecutedasQueueablejobsandothersmaybeexecutedasbatchjobs.
•Multipletasksofthesametype,except“CopyConfiguration”, runningonthesameProductBasket
arecoalescedintoonetaskbeforebeingexecuted,whichsignificantly lowersthenumberofasyn-
chronouscalls.
•Incasethebatchjobhasfinishedexecutingalltasksandtherearenonewqueuedtaskstobepro-
cessed,thebatchjobisaborted.
AEventHandler changes:
•AllofAEventHandler payloadIdcollectionsarenowoftypeSet<Id>.
•AEventHandler hasnewrequiredmethodglobalvirtualTypegetClass() { } whichneedstobe
implemented toworkproperly.Whenimplementing yourowneventhandlersmakesuretoreturna
stringthatcanbeusedfordynamicinstantiation oftheeventhandlerclass.
5$References
Inadditiontostandard,fixedAttributereferences(i.e.retrievingtheAttributevaluesbyreferringtothe
AttributesbytheirnameorId),Configurator supportsseveraldynamicreferenceswhosereturnedvalue
dependsonthecontextinwhichtheyarecalled.Thesereferencesareallprefixedwitha$characterand
areusedinexpressions.
$References providereadaccesstocertainfieldsandattributes.
ThesereferencescanbeusedasapartofaCalculation Attribute’sdefaultvalueexpression, inRulePred-
icatesandActions,andinLineItemDescription expressions. Ifthereferencehaslimitedusage(e.g.can’t
beusedinRules),itwillbepointedoutanddescribedinnextsections.
5.1$Config
ProvidesareferencetotheConfiguration containingthecurrentAttribute.Thesuppliedpropertycanbe
evaluatedasafieldontheProductConfiguration sObject.
Example: {$Config.FieldName}
Fieldsthatcanbereferenced:
•billingFrequency
•contractTerm
•contractTermPeriod
•contractTermPeriodName
•index
•name
•product
•recurrence
•recurrenceName
•status
•validationMessage
•productFamily
•configName
Fieldsthatotherpackagescreatedontheconfiguration objectcanalsobereferenced.
5.2$Opportunity
$Opportunity providesareferencetotheparentOpportunity recordofthecurrentBasket.Theprerequisite
forusageofthisreferenceisthataProductDefinitionforthecurrentConfiguration musthaveanObject
Mapping,andObjectMappingmusthaveFieldMappingsforeveryreferencedfield.
Itisanolderandmorespecialisedversionofthe$Linkedreference.
Example: {$Opportunity:ToFieldName} –wheretheToFieldName isfromOpp_Map
Usageexample: {$Opportunity:Close Date} ,{$Opportunity:Stage}
5.3$Linked
$LinkedprovidesareferencetotheparentSobjectrecordofthecurrentBasket,suchasanAccount,a
Contact,aLead,oraCustomObject.Thisdynamicreferenceprovidesaccesstothatcontainerrecord’s
fields.
Theprerequisite forusageofthisreferenceisthataProductDefinitionforthecurrentConfiguration must
haveanObjectMapping,andObjectMappingmusthaveFieldMappingsforeveryreferencedfield.
Example: {$Linked:ToFieldName} –wheretheToFieldName isfromOpp_Map.
Usageexample: {$Linked:Close Date} ,{$Linked:Stage}
SincetheProductBasketcanbeattachedtomultiplecontainerSObjects,whichcanalsobeofthesametype
(e.g.twoAccounts),theObjectMappingcanbemadesothatitmapsfieldsfromtheProductBasketObject
itself(i.e.FromType=cscfga__Product_Basket__c),andtheFieldMappingstargetthelinkedObject’sfields
throughthelookupreferencenotation.
Exampleusage:{$Linked:Mapped Field 1}
5.4$Parent
UsedexclusivelyontheRelatedProductConfigurations, thisexpressionprovidesareferencetotheimme-
diateparentProductConfiguration.
Usingthisreference,valuesofAttributesandAttributeFieldsfromtheparentcanberetrievedandusedin
calculations andrulesonthecurrentConfiguration. Examples:
•{$Parent:Attribute Name} –theAttributeNameisthenameoftheAttributeontheparentProduct
Configuration.
•{$Parent.Name} –willretrievetheparent’sProductConfiguration name
Usageexamples: {$Parent.Name} ,{$Parent:Selected Item} ,
{$Parent:$Parent:Custom Details.price} ,…
ItispossibletogohigherthanthedirectparentintheConfiguration hierarchybychaining$Parentrefer-
ences.
Usageexample: {$Parent:$Parent:Linked Opportunity Close Date}
NOTE:Nospacesareallowedbetween$Parentandthenameoftheattribute.
ThiscanprovetobeespeciallyusefulwhenRelatedProductsneedtouseinformation collectedatthe
parentconfiguration level,yettheattributesusedtocollecttheinformation ontheparentarealsopresent
ontheRelatedProduct.
Contractdetailsareacommonlyfoundexampleoftheneedtotransferinformation fromaparenttoarelated
product.OftenaRelatedProductwillneedtohavethesamecontractdetailsastheparent,yethavethe
contractAttributesastheyareneededwhenitissoldasastandalone product.
Theinformation obtainedfromtheparentcanthenbeusedtoconstrainordisabletheattributes.These
referencesmayalsobeusedforrulesand‘SetValue’actions.NOTE: Adifferentnotation{$Parent.Name}
thatisusedonacalculationattribute,willresultinthenameoftheProductDefinition(oftheAttribute).It
willnotshowthenameoftheroot/parent configuration.
NOTE:Ifyou’reusingchildconfigurations and$Parenttoreferencethevaluefromtheparent
configuration tothechild,and$Opportunity toreferencethevaluefromOpportunity toeitherof
theconfigurations –makesurebothObjectmappings(oneonthechildandoneontheparent
configuration) havethesamefieldsmapped.
5.5$Lookup
Thisdynamicreferenceallowsde-referencing ofanamedLookupfordynamiclookupqueries.
Dynamiclookupreferencescan’tbeusedinRulePredicatesandActions,andtheusageinLineItemDe-
scriptionsislimitedinasensethatthe$LookupreferencemustbetheonlycontentoftheLineItemDe-
scriptionexpression, sotheconcatenation expressions suchas
“Field Contents: ” & {$Lookup(LookupQuery).Field__c} arenotsupported.
Toproperlyuse$Lookupreference,anamedLookupQuerymustbepreviouslydefined.Fordetails,referto
thesectionofthisuserguidedescribinglookupqueries.Example: {$Lookup(LkpQry):Field_API_Name_-
_c}-whereField_API_Name__cistheAPInameofthefieldwhosevalueisbeingreferenced.
Example: {$Lookup(LkpQry):(AttributeName)} -wheretheAttributeName isthenameoftheAttribute
usedinsteadofthefieldAPIname(nameofthefieldwhosevalueisbeingreferenced). Pleaserefertothe
section‘Dynamiclookup-Queries’formoreinformation onthe$Lookupreference.
5.6$Today
ThisdynamicreferencereturnsaDateobjectvaluecontainingthecurrentdate.
IfthereferenceisusedtosetthevalueofanattributewithaDatedatatype,thepersistedvaluewillbein
anISO8601format(yyyy-mm-dd).
However,ifthetargetattributehasaStringdatatype,thetargetobjectofthisreferenceisanAttributefield,
Configuration field,oraLineItemDescription, orthereferenceisappendedtoastringvalueasapartofthe
Calculation defaultvalue,thenthisreferencewillreturnthecurrentdateformattedpercurrentSalesforce
User’slocalesettings.
SincethisreferencereturnsaDateobjectvalue,calculations whichaddorsubtractintegervaluesanddates
from$TodaywillbeevaluatedasDatecalculations, e.g.ifthecurrentdateisOct15th,2015,theexpression
“{$Today} + 10” willevaluatetoOct25th,2015.
5.7$Name
$NameexpressionreturnsthecurrentConfiguration’s name.It’susedwithoutanyparameters anditsvalue
dependsonthecontextinwhichit’sinvoked.
Itshouldbehavethesameas{$Config.name} .
Intheparent/child hierarchy,$Nameonarootconfigwillshowtheroot’sdescriptionortheConfiguration’s
name(ifoneissetwiththeSetConfiguration Nameaction),whileonthechildConfiguration itwillshow
theRelatedProduct’sname.
5.8$Count
ThisdynamicreferenceshouldbeusedontheConfiguration whichcontainsoneormoreAttributesofthe
RelatedProductattributetype,andtheexpressioninwhichitisusedwillreturnanintegernumberofthe
relatedproductconfigurations heldbyareferencedRelatedProductAttribute.
Example: {$Count(RPName)} –wheretheRPNameisthenameoftheRelatedProductAttributeType.
5.9$Screenflow.md
ReturnsthecurrentScreenflow name.
Example: {$ScreenFlow}
5.10$Round
The$Roundreferenceworksasaroundingfunction:itroundsanumericvaluetoaspecifiednumberof
digits.Forexample,ifanumericAttributeAttributeAhasthevalue1.2345andyouwanttoroundthat
valuetotwodecimalpoints,itwillreturn1.23.
Forinputvalue,$RoundtakestheAttribute’sName(nottheAPIname)andreturnsitsroundedvalueupto
ascaledefinedintheexpressionitself.ThisreferenceshouldbeappliedonlyagainstnumericDataTypes
(Integer,DecimaloraDouble).
Example:{$Round(Attribute A,2)}–whereAttributeAisthenameoftheAttributewhosevalueisbeing
roundedand2isthescale(precision)towhichitshouldberounded.
Usageexamples:
Attribute DefaultValue ScaleValue
AttributeA2.78 22.78
AttributeB{$Round(Attribute A,0)}53.00000
AttributeC2.3456 42.3456
AttributeD{$Round(Attribute C,2)}22.35
AttributeE-2.3656 4-2.3656
AttributeF{$Round(Attribute E,2)}2-2.37
AttributeG2 2
AttributeH{$Round(Attribute G,2)}22.00
Theentire$Roundexpressioncanbeusedinmathematical calculations aswell.
Examples:
{$Round(Attribute A, 2)}+{Attribute B}100/{$Round(Attribute A, 2)}
$RoundcanbeusedintheCalculation’s DefaultValue,inActionssuchasSetValueandinPredicates. It
canbeappliedagainstallnumericsupportingAttributeTypes(UserInput,Calculation, DisplayValue,Radio
Button,SelectList)andshouldtargetonlynumericAttributes.Placing$Roundagainstanon-numeric data
typemightresultininconsistent behaviourandmightcausedataloss.
If$RoundisusedagainstanAttributestringfield(i.e.DefaultValue),itwillresultinacompilation error.
$RoundisnotsupportedforTextDisplay,Lookup,RelatedProduct,Checkbox,DateandPackageSlot
attributetypes.
INFO:$RoundfunctioncanbeappliedtotheAttributePriceandBasePrice
(anexample: {$Round(Attribute Name.Price, 1)} ).
5.10.1RoundingMethods
Bydefault,Configurator useshalfevenround,whichmeansitroundsdownifthesecondtolastdigitis
even(example:2.5willbecome2whenroundedwithscale0),anditroundsupifthesecondtolastdigit
isodd(example:1.5willbecome2whenroundedwiththescale0).
ThiscanbeoverriddenbydefiningaJSONsettingRoundingMode (JSONSettingscsutils)toadesired
roundingmethod.Theavailableroundingmethodsare:down,up,halftouporhalftoeven.Therespective
JSONconfiguration valuesare:down,up,half_uporhalf_even.
5.11$Package
TheConfigurations using$Packageareonlytheslottedconfigurations, thismeansthatchildrenofslotted
configurations cannotdirectlyreference$Package.
Fieldsavailableforaccessin$Packageare:id,name,status,definitionId, definitionName, productFamily,
billingFrequency, contractTerm, contractTermPeriod, andrecurrenceFrequency.
Also,therearefieldsavailableforpackagelineitemsusingthe$Packagereference.Addedaftertheref-
erenceisthepackagelineitemreferencestringandoneofthefollowingfields:name,basePrice,price,
listPrice,discountType, isLineItem,lineItemDescription, isRateLineItem, lineItemSequence, andisRecurring.
5.12$PackageSlot
TheConfigurations using$PackageSlot areonlytheslottedconfigurations, thismeansthatchildrenof
slottedconfigurations cannotdirectlyreference$PackageSlot.
$PackageSlot fieldsavailableforreferencing are:id,name,anddefinitionId.
6ConfiguratorCrossDomainJSAPI
ThemessagingAPIlibrarycontainsasetoffunctionsthatareavailabletocommunicate withtheConfig-
uratorpagefromaniframeorapop-upwindow.Itispossibletousethefunctionality togetthefollowing
information fromaconfiguration:
•getAttribute
•getAttributeFieldValue
•getConfigurationField
andalso,tosetconfiguration values:
•setAttribute
•setAttributeFieldValue
•setConfigurationField
Toincludetoacustompage,addthefollowingtwolineswithintheVFpageitself,asshown:
<apex:page>
<apex:includeScript value="{!$cscfga__Resource.jQuery_min}" />
<apex:includeScript value="{!$cscfga__Resource.cs_messaging}" />
<!-- Custom code here -->
</apex:page>
Whencs_messagingisincludedtoacustomVFpage,theJavaScriptobjectCSMSGisavailablefor
communication withtheConfigurator window.MethodsavailableintheCSMSGobjectare:
// get methods
CSMSG.getAttribute ()
CSMSG.getAttributeFieldValue ()
CSMSG.getConfigurationField ()
// set methods
CSMSG.setAttribute ()
CSMSG.setAttributeFieldValue ()
CSMSG.setConfigurationField ()
// utility methods
CSMSG.setConfiguratorWindow ()
CSMSG.help()
Theendofthissectioncontainsadetailedmethoddescription withparameters used.
6.1Usecaseforcommunicationfromaniframeandexamplecode
Whenaniframeisincludedasapartoftheconfiguration model,itispossibletocommunicate betweenthe
iframeandtheConfigurator windowviathemessagingAPI.Inordertousemessagingtocommunicate it
isnecessarytodothefollowing:
•intheiframepage,includethejQueryandcs_messaging staticresource
•gettheConfigurator pagewindowpropertyandsetitformessaging
•providemethodsforsuccessanderrorcallbacks
•initiatecommunication byusingoneofgetXXXorsetXXXmethods
Iframepageexample:
<apex:page>
<apex:includeScript value="{!$cscfga__Resource.jQuery_min}" />
<apex:includeScript value="{!$cscfga__Resource.cs_messaging}" />
<div id=”info”></div>
<!-- Custom code here -->
<script>
// example of successCallback
function getAttributeCallbackSuccess(value) {
// write custom logic here when message result is received
console.log('getAttrbuteCallback received value : ' + value);
}
// example of errorCallback
function getAttrbuteCallbackError(errorMsg) {
// write custom logic here when error message is received
console.log('getAttrbuteCallbackError received error : ' + errorMsg);
}
// find configurator window from iframe
var winOrigin = parent;
// set configurator window as target for messaging API
CSMSG.setConfiguratorWindow(winOrigin);
// get attribute from configuration
CSMSG.getAttribute('TestAttribute_0', getAttributeCallbackSuccess);
</script>
</apex:page>
6.2Usecaseforcommunicationfromapop-upandexamplecode
Whenapop-upwindowisusedasapartofaconfiguration modelitispossibletocommunicate between
thepop-upwindowandtheConfigurator windowviathemessaging API.Inordertousemessaging to
communicate itisnecessarytodothefollowing:
•inthepop-upwindowVisualforce pageincludethejQueryandcs_messaging staticresource
•gettheConfigurator pagewindowpropertyandsetitformessaging
•providemethodsforsuccessanderrorcallbacksinitiatecommunication byusingoneofthegetXXX
orsetXXXmethods
Pop-uppageexample:
<apex:page>
<apex:includeScript value="{!$cscfga__Resource.jQuery_min}" />
<apex:includeScript value="{!$cscfga__Resource.cs_messaging}" />
<div id=”info”></div>
<!-- Custom code here -->
<script>
// example of successCallback
function getAttributeCallbackSuccess(value) {
// write custom logic here when message result is received
console.log('getAttrbuteCallback received value : ' + value);
}
// example of errorCallback
function getAttrbuteCallbackError(errorMsg) {
// write custom logic here when error message is received
console.log('getAttrbuteCallbackError received error : ' + errorMsg);
}
// find configurator window from pop-up window
var winOrigin = window.opener;
// set configurator window as target for messaging API
CSMSG.setConfiguratorWindow(winOrigin);
// get attribute from configuration
CSMSG.getAttribute('TestAttribute_0', getAttributeCallbackSuccess);
</script>
</apex:page>
6.3ListofmethodsavailableinCSMSGobject
6.3.1CSMSG.getAttribute(attrRefId,successCallback,errorCallback);
Parameter Description
attrRefId AbsoluteattributereferenceId.ChildConfiguration Attributesare
addressedinaformatthatcontainstheconfiguration prefix.
successCallback Optional.Callbackmethodthatwillreceivetheresultofthe
messagingcommandwhenamessagingresponseisreceivedand
commandsuccessfully executed.
errorCallback Optional.Callbackmethodthatwillreceivetheerrormessagewhen
amessagingresponseisreceivedandacommandexecution
finishedwithanerror.
6.3.2CSMSG.getAttributeFieldValue(attrRefId,fieldName,successCallback,errorCallback);
Parameter Description
attrRefId AbsoluteattributereferenceId.ChildConfiguration Attributesare
addressedinaformatthatusestheconfiguration prefixbeforethe
attributename.Example: Related_Product_0:Child_Att_0
fieldName Attributefieldnamethatneedstoberetrievedasresultof
messagingoperation.
successCallback Optional.Callbackmethodthatwillreceivetheresultofthe
messagingcommandwhenamessagingresponseisreceivedanda
commandsuccessfully executed.
errorCallback Optional.Callbackmethodthatwillreceivetheerrormessagewhen
amessagingresponseisreceivedandacommandexecution
finishedwithanerror.
6.3.3CSMSG.getConfigurationField(cfgRefId,fieldName,successCallback,errorCallback);
Parameter Description
cfgRefId Configuration referenceId.
fieldName Configuration fieldnamethatneedstoberetrievedasaresultofa
messagingoperation.
successCallback Optional.Callbackmethodthatwillreceivetheresultofamessaging
commandwhenamessagingresponseisreceivedandthe
commandsuccessfully executed.
errorCallback Optional.Callbackmethodthatwillreceivetheerrormessagewhen
amessagingresponseisreceivedandacommandexecution
finishedwithanerror.
6.3.4CSMSG.setAttribute(attrRefId,value,successCallback,errorCallback);
Parameter Description
attrRefId AbsoluteattributereferenceId.ChildConfiguration Attributesare
addressedinaformatthatusesaconfiguration prefixbeforethe
attributename.Example: Related_Product_0:Child_Att_0
value Valuethatwillbesettoaspecifiedattribute.
successCallback Optional.Callbackmethodthatwillreceivetheresultofamessaging
commandwhenamessagingresponseisreceivedandacommand
successfully executed.
errorCallback Optional.Callbackmethodthatwillreceivetheerrormessagewhen
amessagingresponseisreceivedandacommandexecution
finishedwithanerror.
6.3.5CSMSG.setAttributeFieldValue(attrRefId,fieldName,value,successCallback,errorCallback);
Parameter Description
attrRefId AbsoluteattributereferenceId.ChildConfiguration Attributesare
addressedinaformatthatusestheconfiguration prefixbeforethe
attributename.Example: Related_Product_0:Child_Att_0
fieldName Attributefieldnamethatneedstoberetrievedastheresultofa
messagingoperation.
value Valuethatwillbesettoaspecifiedattributefieldname.
successCallback Optional.Callbackmethodthatwillreceivetheresultofamessaging
commandwhenamessagingresponseisreceivedandthe
commandsuccessfully executed.
errorCallback Optional.Callbackmethodthatwillreceivetheerrormessagewhen
amessagingresponseisreceivedandacommandexecution
finishedwithanerror.
6.3.6CSMSG.setConfigurationField(cfgRefId,fieldName,value,successCallback,errorCallback);
Parameter Description
cfgRefId Configuration referenceId.
fieldName Configuration fieldnamethatneedstoberetrievedasaresultofa
messagingoperation.
value ValuethatwillbesettoaspecifiedConfiguration FieldName.
successCallback Optional.Callbackmethodthatwillreceivetheresultofamessaging
commandwhenamessagingresponseisreceivedandacommand
successfully executed.
errorCallback Optional.Callbackmethodthatwillreceivetheerrormessagewhen
amessagingresponseisreceivedandacommandexecution
finishedwithanerror.
Thereisanadditionalhelp()methodthat,whenusedintheconsole,displayshelpinformation aboutsup-
portedmethodsintheCSMSGobject.
>>> CSMSG.help()
Availablemethods:
•CSMSG.getAttribute(attrRefId, successCallback, errorCallback)
•CSMSG.getAttributeFieldValue(attrRefId, fieldName,successCallback, errorCallback)
•CSMSG.getConfigurationField(cfgRefId, successCallback, errorCallback)
•CSMSG.setAttribute(attrRefId, value,successCallback, errorCallback)
•CSMSG.setAttributeFieldValue(attrRefId, fieldName,value,successCallback, errorCallback)
•CSMSG.setConfigurationField(cfgRefId, fieldName,value,successCallback, errorCallback)
PleasenotethatsuccessCallback anderrorCallback paramsareoptional.Forconvenience, CSMSG.CFG
containsalistofavailableConfigurationFields tobeusedasaparametertoavoidanyeventualtypoerrors.
7Enhancedcontrolfornavigationinproductconfiguration
InordertogiveuserstheabilitytocontrolwheretheywanttogooncancellingandonfinishingtheProduct
Configuration, thecurrentfunctionality hasbeenexpandedwithanewparameter–cancelURL.
Customisation ofbuttonsorURLmodification candefinetheendingpointsforcancellingandfinishinga
ProductConfiguration (addinganewProductConfiguration oreditinganexistingProductConfiguration).
Inbothcases,withmodification oftheretURLandcancelURLparameters intheURL,theendpointmay
beanyrecord,apexpageorexternalwebpage.
7.1Possiblecombinations
Thesearepossiblecombinations forProductConfiguration flows.Parameters canholddifferentsetsof
values.Therearerulesastowhichcombinations arepossible.
Valuesofparameters canbe:
•configId=ProductConfiguration Id
•linkedId=Opportunity Id,OfferId,BasketId
•retURL=anyobjectId,accordingtorulestowhichtheyareusedinflowcontrol,anyapexpageand
anywebpageURL
•cancelURL=anyObjectId,anyapexpage,anywebpage
NOTE:Allparameters musthave%2Finfrontofthem(withoutthequotationmarks).
7.2Specialconsideration
PleasenotethatallpagesinSalesforcethatarepartofaPackageneedtohaveapackageprefixonthemto
workonCommunities. ThisisduetotheSalesforcespecificbehaviourthatisdescribedintheirdocumenta-
tion.Forexample,axmlioadvancedwizard pagewillbecscfga__xmlioadvancedwizard onCommunities.
Also,pleasepayspecialattentionto‘/’and‘\’.URLsuse‘/’andthosecharacters, alongwithotherrules,
needtobeURLencoded(/->%2Fetc.).
IMPORTANT :EnhancedcontrolfornavigationinProductConfiguration isnotsupportedin
Lightning.
7.3Implementationexample
Whenweneedthisfeature,weneedtoaddaplaceonSalesforcewheretheredirectiontosamepagewith
thenewparameters willhappen.TheeasiestwaytodothisisbyaddingaJavaScriptbutton.
ThefollowingexampleisforaddingaJavaScriptactiononabuttonontheOpportunity’s layout.Asimple
redirectiontoaURLwiththegivenparameterisenough.(Parameters arehardcoded, theycanbeadded
dynamically, etc.).
Anexampleofthecustombutton:
Wecanalsoredirectfromanypagewithgivenparameters. Inthiscase,weredirecttoapagethatreturns
thePageReference value.
Page:
Button:
Controller:
NOTE:DuetoSalesforceissueswithURLvaluesinparameters, werecommend thefirstoption
whendealingwithURLstopagesoutsideofSalesforce.
Insummary,allregularUserjourneysworkthesameasbefore.
Manipulation ofparameters canbedonebyusingJavaScript,i.e.addingnewbuttons,andsimilarmethods.
Alwaysensurethatatleastoneparameter(linkedIdorretURL)holdstheIdofrecordsonwhichthejourney
originated(parentrecord).
8JSONattachmentsstorageforAttributedata
Attributedatacanbestoredinanattachment totheProductConfiguration object.Theattachment will
holdAttributeandAttributeFielddataintheJSONformat.
Previouslytothisfunctionality eachattributeinstancewassavedasaseparaterecordinthedatabaseand
wasaccountedtowardsdatabasespaceusageatafixedrateof2Kperrecord,regardlessoftheactual
amountofdataintherecord.
Attachments areaccountedforbytheiractualsizeandarestoredseparately,outofthedatabase,inaless
costlystoragemedium.Thisbringsamonetarysavingandbetterdatabaseperformance.
ThefeaturecanbecontrolledattheAttributeDefinitionlevel.ForAttributesthatshouldbesavedinat-
tachments, opentheirAttributeDefinitionobjectandticktheStoreasJSONcheckbox.
Limitationsandconsiderations:
•LineItemattributeswillnotbesavedinattachments becausetheyrepresentpriceitemsandneed
tobeusableforreporting.Thestoragemediumdependsontheruntimevalueofthe‘IsLineItem’
fieldontheAttribute,anditispossiblethatthesameattributeissavedinadifferentstoragemedia
dependingonwhethertheyareLineitems,atthatparticulartime.
•RelatedProductAttributesareneversavedinattachments becausetheyareneededforreferentialin-
tegritybetweenparentandRelatedProducts.AvalidationruleontheAttributeDefinitionwillprevent
incorrectcombinations oftheAttributetypeandtheStoreasJSONcheckboxvalues.
•Configurator doesn’tprovideawaytomass-migrate existingProductConfigurations toattachments
whenanAttributeDefinitionismarkedforJSONstorage.WheneditingexistingProductConfigura-
tions,Attributedatawillbeloadedfromtheavailablestoragemedium,whicheveritis,andthenew
storagesettingwillberespectedonthenextsave.
•IftheAttributeobjecthasbeencustomised byaddingfieldsand/orlookuprelationships toit,these
willbesavedintheattachments. However,anyvalidationrules,customtriggers,workflows,etc.,on
AttributeswillnolongerworkonthoseinstancesofAttributesthataredesignated totheattachment
storage.
•Referentialintegrityonlookuprelationships, onattachment-stored attributeswillnotbeenforced.
•TriggersaddedtotheAttributeobjectwillnotbeinvokedonchangestoattachment-stored Attribute
instances.
•CustomprocessesthatloadProductConfiguration datadirectlyfromthedatabasewillnolongerwork
correctly.ItisadvisedtousetheConfigurator APItoloadProductConfiguration data,regardlessof
whereitisstored.
•TheJSONexport/import toolwillnotexportOfferscorrectlyiftheycontainProductConfigurations
withattachment-stored Attributes.ItisadvisedtocleartheStoreasJSONcheckboxonallAttribute
DefinitionsthatareusedinOffers,re-saveallProductConfigurations intheOffersthataretobe
exported,andthenexportthem.Aftertheexport,theStoreasJSONcheckboxes canberestoredto
theirpreviousstate.
Theimplementation ofthisstoragemechanism requiredthatallclassesbeupgradedtoarecent(Force.com)
APIlevel.ThisupgradebringssomesubtlechangesinhowtheplatformandthesystemAPIwork.The
development teamhascompensated thesedifferences asmuchaspossible,andforthemostpartConfig-
uratorwillworkinthesamewayaspreviously.However,itwasnotpossibletocompensate for2classes
ofdifferences:
•Customisation classesinanorg’slocalnamespace werepreviouslyloadableandusablebyConfigu-
ratoreveniftheyweredeclaredwiththepublicaccessmodifier.Allcustomisation classes(Lookup,
Configuration, LogSink)mustbedeclaredglobal.Onlythepartoftheclassdeclaration (usuallythe
firstwordintheApexclassfile)shouldbechangedfrompublictoglobal,ifit’snotalreadydefined
asglobal.Allthemethodsintheclasscanremaindeclaredaspublic.
•Anydeclarativereferencestoobjectsandfieldsmustnowbefullyqualifiedwiththenamespace, even
iftheobject/field isfromtheConfigurator package.Thereareanumberoflocationswherethese
declarativereferencescanbefound.Tomakeiteasyforcustomerstofindthemall,theLinttoolwas
createdthatwillanalysethestateoftheorgandreportallinstancesthatneedtobeupdated.Forall
detailsregardingtheLinttoolpleaseseeitsUserguide.TheLinttoolcanberunpriortotheupgrade
ofConfigurator, toassessthescaleofchangesthatwillneedtobedone.Attemptstocorrectthe
reportederrorsbeforeupgradingConfigurator willnotbepossiblebecausetheywillbepreventedby
theConfigurator’s currentvalidationrules.
9ConfiguratorPageCustomization(JavaScript,CSS,HTML,Apex)
Whenneeded,itispossibletoextendtheEditProductConfiguration pagewithcustomresources(JavaScript,
CSS,HTML,Apex)thatareavailableintheorgas“StaticResources”. Itispossibletoextendstandardand
customConfigurator pageswiththistechnique,andthesameprincipleisappliedalsoforOfferandBas-
ketpages.AllcustomresourcesareincludedatthebottompartoftheConfiguration Page,sotheycould
overloadalreadyexistingpageresources.
Possibleusecasesforemployingthistechnique:
•Addadditionalstyling(CSS),markup(HTML),orJavaScriptcodethatisavailableonthepagebut
outsidetheConfigurator form,andoutsidetheruleexecutioncontext.
•Includedresourcesaregloballyavailableforallproductpagesorgwide.Thisisvaluableinscenarios
whentheJavaScriptcodeonthepageneedstorunonthepage,butoutsidetheJSActionscontext
andruleexecutionprocess.
•IncludedresourcesareavailableforallConfiguration Pagesorgwide,soifyouhavemanycustom
pagesandneedtoapplyacertainCSSstyle,thisistherecommended waytodoit.
•IfyouneedtohaveyourcustomJavaScriptlibraryavailableforallConfiguration Pagesintheorg-this
istherecommended waytodoitaswell.ItmayreducetheamountofcodeneededinJSActionsand
reducethemaintenance ofJSActions-especiallyiftheJavaScriptcodefromJSActionsisduplicated
onmanyproductdefinitions(andexportedtoarchivedfiles).
•IfyouneedacustomapexcodetoexecuteontheConfiguration Page,youcancreateapexplugin
classesandinvokethemintheUXEngine.
Formoredetails,pleaserefertothedocument,‘CSConfigurator -UXEngine-Plugins(HTML,CSS,JavaScript,
Apex)’.
10ExternalizedConfigurationStorage
NOTE:Thisisapilotfeature.Otherproductcomponents havenotyetbeentestedwithit,and
integrations thatwouldusethefullpotentialofthefeatureareyettobeimplemented. Imple-
mentationteamsareencouraged totryoutthefeaturethoughandprovidefeedback.
ProductConfigurations cannowbereplicatedtoanexternaldatabase,therebyreducingtheirstoragefoot-
printonSFDC,improvingperformance whenloadingtheminUXEngineormodifyingthemviatheConfig-
uratorService.
Thisfeaturehasbeendesignedtobesymmetrical withrespecttoConfiguration storagemechanisms wher-
everitmakessense.Recognizing thatallConfigurations untilnowhavebeenstoredonSFDCandtheneed
forbackwardscompatibility withminimumworkontheprojects’side,thefeaturemakesSFDCstoragethe
defaultmechanism. However,thebelowtextuseswordslikeLocal,Remoteetc.becausetheyarerelative
tothepointofview.Ifaconfiguration isupdatedontheConfigurator Serviceside,thatversionwillbe
consideredLocal,anditwillbereplicatedtoSFDCwhichistheRemoteinthisscenario.
10.1EnablingExternalizedConfigurationStorage
Toenableexternalized storageofProductConfigurations, makesureyourorgisprovisioned forusingCon-
figuratorServiceoninstanceswithaversionR35ornewer.Afterthat,itisnecessarytosubscribeto
platformeventsthatarepublishedwheneverareplicatedconfiguration getsmodified.Tosubscribetoall
suchevents,sendaPOSTHTTPrequesttothe/platformEventSubscription endpointwiththefollow-
ingJSONpayload: { "eventName": "cscfga__Configuration_Replication_Event__e" } .Ifyouwish
tounsubscribe, sendanidenticalDELETEHTTPrequesttothesameendpointwiththesamepayload.
YoucanusethefollowingsnippettosubscribetoallreplicationeventsviatheDispatcherService:
csutil.DispatcherRequestUtil dispatcherUtil = new csutil.DispatcherRequestUtil(
salesforceCertificateName,
dispatcherServiceEndpoint
);
dispatcherUtil.sendRequest(
'POST',
'!!dispatcher prefix for cfg svc!!/platformEventSubscription',
JSON.serialize(
new Map<String, String> {
'eventName' => 'cscfga__Configuration_Replication_Event__e'
}
)
);
10.2SourceofTruthfield
ThenewSourceofTruthfieldontheProductConfiguration objectcanhavethefollowingvalues:
•SFDC Database only -Thedefaultoldbehavior.ThisvalueornovalueinsidetheSoTfieldindicates
thattheconfiguration isnotreplicatedandisonlypresentandusableonSFDC.
•SFDC Database replicated to external -Theconfiguration ispresentinboththeSFDCDatabase
andtheexternalstorageinitsfullform.Modifyingtheconfiguration onSFDCwillalsomodifyits
externalreplicaandmodifyingexternalreplicawillalsoupdateitsSFDCreplica.Thisvalueallowsfor
bothbackwardscompatibility andbetterperformance intheUXenginewhenloadingandsavingthe
configuration.
•External Database replicated to SFDC -Theconfiguration ispresentinitsfullformonlyinthe
externaldatabase,SFDCreplicaisDehydrated whichmeansitcontainsnoattributesandnorelated
products.Itonlycontainstherootconfiguration withthecorrectpricesandpriceadjustment attributes
tokeeptherolluppricefieldsaccurate.Changesdonetoeitherwillbereflectedtotheotherone.
•External Database only -Theconfiguration ispresentonlyintheexternalstorage
10.3CurrentReplicationStatusfield
AnewfieldfortheCurrentReplication StatuswasaddedtotheProductConfiguration. Itispopulatedonly
forreplicatedconfigurations. Thesearethepossiblevaluesandtheirmeaning:
•Synchronized -bothconfigurations areinsynci.e.theyareidentical.Modifyingeitherwillstartthe
replicationprocessandmodifytheother.
•Outbound sync initiated -thelocalconfiguration waschanged,changesneedtobereplicated
tothereplicatedconfiguration. Thereplicatorwillautomatically updatethereplicatedconfiguration.
Oncechangesarereplicated,bothconfigurations willbesetbacktoSynchronized .Aconfiguration
canbenormallyusedwiththisstatus.
•Inbound sync initiated -thereplicatedconfiguration waschanged,thelocalconfiguration islocked
andshouldnotbeused.Allnativeconfigurator APIswillthrowexceptionswhenusingthemforcon-
figurationswiththisstatus.Ifreplicationisused,itistheresponsibility ofotherproductcomponents
andcustomizations tocheckforthisstatusandnotattemptchanges.Thereplicatorwillautomatically
updatethelocalconfiguration. Oncechangesaredonetothelocalconfiguration, bothwillbesetback
toSynchronized automatically.
•Local delete initiated -thelocalconfiguration wasdeleted,itislockedandmarkedforremoval
andassuchshouldnotbeused.Allnativeconfigurator APIswillthrowexceptionswhenusingthem
forconfigurations withthisstatus.Thereplicatorwillautomatically removebothconfigurations.
•Remote delete initiated -thereplicatedconfiguration wasdeleted,thelocalconfiguration gets
lockedandmarkedforremovalbythereplicatorandassuchshouldnotbeused.Allnativeconfigu-
ratorAPIswillthrowexceptionswhenusingthemforconfigurations withthisstatus.Thereplicator
willautomatically removebothconfigurations.
•Replica removed -thereplicatedconfiguration’s SourceofTruthfieldissetbacktoSFDC Database
onlyandisnolongerreplicated,itscounterpart getsmarkedandremovedautomatically bytherepli-
cator.Whileinthisstate,thelocalconfiguration shouldnotbemodified.Allnativeconfigurator APIs
willthrowexceptionswhenusingthemforconfigurations withthisstatus.
NOTE:Therelativityofpointofviewapplieshereaswell.IfthevalueofachangedConfiguration
record’sCurrentReplication StatusfieldonSFDCisOutboundsyncinitiated,thecorresponding
Configuration recordinexternalstoragewillbeInboundsyncinitiatedandviceversa.
10.4ReplicationModefield
Thereplicatedconfigurations alsohaveanewReplication Modefieldwhichcanhavethefollowingvalues:
•Hydrated-Configuration ispresentinitsfullformwithallattributesandrelatedproducts
•Dehydration initiated -Configuration issetfordehydration, itwillsoonbecomeDehydrated and
assuchshouldnotbeused.Allnativeconfigurator APIswillthrowexceptionswhenusingthemfor
configurations withthisreplicationmode.Thereplicatorwillautomatically dehydratetheconfigura-
tionandsetitsReplication ModetoDehydrated .
•Dehydrated -Onlyrootconfiguration ispresentonSFDC,noattributesorrelatedproductsexiston
it.Pricesandstatusesremainaccurate,asifthefullconfiguration ispresentonSFDC.Additionally,
priceadjustment lineitemsareaddedforOne-OffandRecurringchargestoadjusttherollupfields.
Lineitemattributeswillbeserializedtotheserializedlineitemsfieldandwillcontaintheirname,
description, price,information ifitisrecurringornot,andattributedefinitionid.
•Hydration initiated -Configuration issetforhydration,itwillsoonbecomeHydratedandassuch
shouldnotbeused.Allnativeconfigurator APIswillthrowexceptionswhenusingthemforconfigu-
rationswiththisreplicationmode.Thereplicatorwillautomatically hydratetheconfiguration andset
itsReplication ModetoHydrated.
10.5ReplicationApexAPI
Noneofthenewfieldsdescribedabovecanbechangedmanually,theycanonlybechangedusingthe
ApexAPIdescribedinthefollowingsection.
ToreplicateProductConfiguration(s) totheexternaldatabaseusethefollowingAPI:
cscfga.ConfigurationReplicationService.replicateConfigurationsToExternalRepo(Set<Id> configurationIds);
ThiswillsettheSourceofTruthfieldtoSFDC Database replicated to external andtheCurrent Repli-
cation Mode toOutbound sync initiated .Thereplicatorwillthenpicktheplatformeventsentbythe
SFDCandreplicatetheconfiguration totheexternaldatabase.Oncetheconfiguration isreplicated,the
replicatorwillsetitsCurrent Replication Mode toSynchronized .Allnewlyreplicatedconfigurations
havetheirReplication Mode settoHydrated.
Toremoveconfiguration replicasandmakethemSFDC Database onlypleaseusethisAPI:
cscfga.ConfigurationReplicationService.deleteConfigurationReplicas(Set<Id> configurationIds);
Todeletereplicatedconfigurations youcaneitherusenativeConfigurator APIsfordeletingordirectlyby
calling:
cscfga.ConfigurationReplicationService.deleteReplicatedConfigurations(Set<Id> configurationIds, Boolean synchronousDelete);
ThesecondsynchronousDelete parameterdetermines ifyouwantbothconfigurations deletedbytheend
ofthetransaction orbysettingtheirstatusestoLocal delete initiated andRemote delete initiated
respectively andlettingthereplicatorperformthedelete.
Todehydrateconfigurations usethefollowingAPI:
cscfga.ConfigurationReplicationService.dehydrateConfigurations(Set<Id> configurationIds);
Thiswillmarktheconfigurations asDehydration Initiated andthereplicatorwillperformthedehydra-
tion.
Tohydrateconfigurations usethefollowingAPI:
cscfga.ConfigurationReplicationService.hydrateConfigurations(Set<Id> configurationIds, Boolean synchronousHydration);
Depending onthesynchronousHydration parameter,thisAPIwilleitherfirstsettheConfiguration(s) to
Hydration Initiated andletthereplicatorperformthehydration,oritwilldoitsynchronously sothat
bytheendoftheAPIcallconfigurations willbefullypresentonSFDC.Thisisusefulwhenperforming
operationsonconfigurations thataredehydrated.
10.6DehydratedConfigurations
Dehydrated Configurations aremissingalloftheirattributesandalloftheirrelatedproductsonSFDC.Their
pricesandstatusesremainthesametokeepthepricingvalidinconfiguration containerssuchasproduct
baskets,aswellaskeepingitaccessible.SerializedlistofLineItemAttributesisstoredtotheSerialized
Line Items fieldonConfiguration tomakethemaccessiblewithouthydratingtheConfiguration. Thisway
theytakeupmuchlessspace,buttheyintroduceanewsetofchallengeswhenoperatingonthem.
Configurator APIsareawareofconfigurations potentiallybeingdehydrated andcanautomatically hydrate
themsynchronously whenanAPIliketotalscalculation, cloningorothersareinvokedonthem.Bydefault,
allConfigurator APIswillthrowexceptionswheninvokinganyofitsAPIsondehydrated configurations.
Ifyouwanttoenableautomatichydration,pleasecreateanewcsutilJSONcustomsettingentrycalled
ExternalConfigurationStorageSettings withtheJSONvalue:{ "onTheFlyHydration": true } .
Configurator UXengineisalsoawareofdehydrated configurations. Whenloadingaconfiguration inthe
Configurator UIeditscreenitisgoingtoloaditdirectlyfromtheexternalstoragewithouthydratingit.Once
theconfiguration ispersisteditwillfirstbestoredtoSFDC,replicatedtotheexternalstorageandthen
dehydrated againbythereplicator.Allofthisisdoneautomatically bythereplicatormechanism. Loading
configuration directlyfromexternalstorageismuchfastercomparedtotheusualwayofloadingitfrom
Salesforce.
Whendeveloping APIsthatoperateonProductConfigurations andusingtheexternalized storagefunc-
tionality,pleasemakesureyourAPIisawareofConfigurations Current Replication Status andRepli-
cation Mode .ThereisaspecialAPIavailableforthatpurpose.
cscfga.ConfigurationReplicationService.checkAndPrepareReplicatedConfigurations(Set<Id> configurationIds, Boolean hydrateIfNecessary);
Thismethodwillcheckifanyoftheprovidedconfigurations isreplicatedandiftheyhavereplicationstatuses
ormodesthatshouldpreventanyoperationsonthem.IfhydrateIfNecessary parameterissettotrue,
thendehydrated configurations willbesynchronously hydrated.Inorderforthismethodtoworkproperly,
pleasecreateacsutilJSONsettingnamedExternalConfigurationStorageSettings withtheJSONvalue
{ "onTheFlyHydration": true } .
OncehydratedbytheConfigurator APIs,configurations willnotdehydratethemselves automatically except
inthecaseofConfiguration UXEngineeditjourney(Configurator UI)orbeingupdatedfromtheConfigurator
Serviceasaresultofthe/modifyConfiguration endpoint.
NOTE:Tokeepthebenefitsofhavingdehydrated configurations, pleasemakesureyoudehy-
dratethemmanuallybyusingascheduledbatchjobduringthetimetheorgisinactive.Ifyou
aresureyourAPIoperationswillbeusedstandalone andnotasapartofalargertransaction,
thenyoucandehydrateconfigurations onceyourAPIisfinishedwithprocessingthem.
10.7ConfiguratorServiceDataSourceConfiguration
Whenprovisioning userstousetheConfigurator Serviceitisimportanttounderstand whichuserswillbe
performing whichactionswithrespecttoexternalstorage.
Forexample,ifremoterevalidation isusedforconfigurations thatarenotreplicated(SFDC Database only
sourceoftruth),thenitisimportanttospecifythedatasourcepersistertoSalesforcefortheuserinvoking
therevalidation, whichwillbeperformedremotely.Iftheconfiguration thatisbeingrevalidated remotely
isreplicated,thenthisusershouldbeprovisioned withthedatasourcepersistersettoPostgres/External
Database.
Userssendingrequeststothe/modifyConfigurations endpointshouldalsotakethisintoaccount.Sales-
forceonlyconfigurations shouldbemodifiedbyusersthathaveSalesforcesetasthedatasourcewhereas
replicatedconfigurations shouldbemodifiedbytheuserthathasPostgres/External databasesetasitsdata
source.
Thisinformation isspecifiedduringuserprovisioning andisstoredintheSecurityService.Bydefault,
Salesforceisusedasthedatasource.
11Glossary
AttributeDefinitions
Aproductwillhaveoneormoreattributesthatmakeupthedatathatistobecollectedtoconfigurethe
productandspecifytheordercompletely. Aswellasinformation gathereddirectlyfromthecustomer,
attributescanholdtheresultsofcalculations, datafromelsewhereinthisSalesforceorganisation anddata
generatedintheconfiguration byrulesforuseindownstream businessprocessessuchasorderfulfilment
andbilling.
AttributeTypes
AnAttributevaluecanbeselected,lookedupfromotherdata,calculated,orinputbytheUser.Itispossible
thatmultiplevaluesarenecessaryasanattributetype.
Configuration Screen
Configuration screensaresetupwhendefiningproducts.Configuration screensgiveonetheabilityto
groupsimilarlogicalattributeswithinscreenstoguideonethroughtheProductBasketsetupprocess.
Charges
Chargesarethenonattributeboundpricingelementsthataregeneratedfromthediscountfieldonthe
configuration.
Constraints
Anattributemayalsohaveconstraints setthroughtheadministration screens;thesemayincludeamax-
imumorminimumvalue,oramandatory value.Defaultvaluescanbepre-setwithintheconfiguration
screens
Definingaproduct
ThereareanumberofstepsthatanAdministrative Usermustgothroughtodefineeachproductviz.cat-
egories,definitions,attributes,rulesetc…Thisisdrivenbythebusinessneed.
Hierarchies: Parent/Child
Parent/Child hierarchiescanbeassignedtocategoriesanddefinitionsduringsetup;thesearerepresented
inaninformation tree.Thishierarchical approachallowsflexibilitywhendefiningrelationships between
groupsofproducts.
LineItems
AnAttributecanappearasalineitemintheProductConfiguration, forsummary,quotingandinvoicing
purposes.Itispossibletosettheorderingofsuchattributesandassignadescriptive nametoitthatis
differentfromtheattributename.
Offers
Apredefinedsetofconfigurations usedforeasiercreationofnewproductbaskets.
Pricing
Maximum,minimum,andbasepricesconstraints canbesetaroundattributesthatmakeupaproduct.
ProductBasket
ProductBasketsarethefinalresultoftheconfigurations process,andisthesetofconfiguredproducts
and/orservices.OnProductBasket’sdetailpagelineitemsfrombothparentandchildConfigurations
arelistedalong.AProductBasketcancontainmultipleConfigurations fromdifferentavailableproducts.
Basketscanbecreatedwithnodataaboutthefinalclientbeingnecessary. Thisdoesn’tmeanaBasket
canbecreatedwithoutits‘parent’record(i.e.Opportunity orAccount).
ProductCategories
ProductCategoriesarethehighest-level groupingsavailabletoanAdministrative Userandareusedto
drawtogetheragroupofProductsthatarerelated.ThishelpstheSalesUserconfiguring theproductas
partofanordertoquicklyaccessthegroupofproductsthattheyrequire.
ProductDefinitions
Eachproductissetupwithaname,andmayhaveadescription, beassignedacategory,andanactive
status.Eachproductrequiresanarrayofmetadatainordertoexistwiththenecessaryrulesandcontrols
thatgovernitsuse.ThismetadataAttributes,typesofattributes,actions,predicates,etc.,aresetupusing
theadministration screens.
RulesactingbetweenAttributes
Rulesareindependent ofAttributes. Theyaredefinedaslogicalstatements usingsimpleformulae.An
administrator canbuildupasetofrules–ineffectalibrary.Theserulescanbeappliedtoattributesduring
thevalidationprocess.
ValidationonanAttribute
AnAttributecanbevalidatedeitheragainstaparameterdefinedintheadministration screensduringat-
tributesetup,oranattributecanbevalidateddynamically againstanexternallyreferenceddatasource
withinSalesforce.