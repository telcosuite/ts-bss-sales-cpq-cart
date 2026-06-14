# Sales, CPQ, And Cart TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `sales_cpq_cart` in suite database `ts_bss_commercial`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF679 | `references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification/TMF679-Product_Offering_Qualification-v5.0.0.oas.yaml` | `checkProductOfferingQualification`, `queryProductOfferingQualification` | offering_qualification; serviceability_decision references |
| TMF645 | `references/tmforum-open-apis/openapi-specs/TMF645_ServiceQualification/TMF645-Service_Qualification_Management-v5.0.0.oas.yaml` | `checkServiceQualification`, `queryServiceQualification` | serviceability_rule; serviceability_decision; offering_qualification references |
| TMF680 | `references/tmforum-open-apis/openapi-specs/TMF680_Recommendation/TMF680_Recommendation_Management_API_v4.0.0_swagger.json` | `queryProductRecommendation` | journey_definition; journey_state; treatment_decision; recommendation_usage; ai_model_governance references |
| TMF648 | `references/tmforum-open-apis/openapi-specs/TMF648_QuoteManagement/TMF648_Quote_Management_API_v4.0.0_swagger.json` | `quote` | quote; quote_item_snapshot |
| TMF663 | `references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart/TMF663-Shopping_Cart-v5.0.0.oas.yaml` | `shoppingCart` | shopping_cart; cart_item_snapshot; customer_draft_action references |
| TMF699 | `references/tmforum-open-apis/openapi-specs/TMF699_Sales/TMF699_Sales_Management_API_v4.0.0_swagger.json` | `salesLead` | sales_opportunity; channel_attribution; marketplace_listing references |
| TMF668 | `references/tmforum-open-apis/openapi-specs/TMF668_PartnershipType/TMF668_Partnership_Type_v4.0.0_swagger.json` | `partnership`, `partnershipSpecification` | partnership_type; partner_profile_extension; api_subscription references |
| TMF651 | `references/tmforum-open-apis/openapi-specs/TMF651_AgreementManagement/TMF651_Agreement_Management_API_v4.0.0_swagger.json` | `agreement`, `agreementSpecification` | agreement_template; commercial_term_version; partner agreement references |
| TMF622 | `references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder/TMF622-ProductOrdering-v5.0.0.oas.yaml` | `cancelProductOrder`, `productOrder` | product_order; product_order_item; order_decomposition_plan; customer_draft_action references |
| TMF678 | `references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill/TMF678-CustomerBill-v5.0.0.oas.yaml` | `appliedCustomerBillingRate`, `billCycle`, `customerBill`, `customerBillOnDemand` | customer_bill; bill_item; billing_adjustment; revenue_margin_scenario references |
| TMF736 | `references/tmforum-open-apis/openapi-specs/TMF736_RevenueSharingAlgorithmManagement/TMF736-Revenue_Sharing_Algorithm_Management-v5.0.0.oas.yaml` | `partyRevSharingAlgorithm` | revenue_sharing_model; commission_trigger_context references |
| TMF737 | `references/tmforum-open-apis/openapi-specs/TMF737_RevenueSharingReportManagement/TMF737-Revenue_Sharing_Report_Management-v5.0.0.oas.yaml` | `partyRevSharingReport` | revenue_sharing_report; commission_trigger_context references |
| TMF738 | `references/tmforum-open-apis/openapi-specs/TMF738_RevenueSharingModelManagement/TMF738-Revenue_Sharing_Model_Management-v5.0.0.oas.yaml` | `partyRevSharingModel` | revenue_sharing_model; revenue_sharing_report |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql` under schema `sales_cpq_cart`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `sales_cpq_cart.sales_opportunity` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.channel_attribution` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.commission_trigger_context` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.offering_qualification` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.recommendation_usage` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.quote` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.quote_item_snapshot` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.shopping_cart` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.cart_item_snapshot` | Starter table for Sales, CPQ, And Cart; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| `sales_cpq_cart.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF679 `checkProductOfferingQualification` | `sales_cpq_cart.offering_qualification` | `/checkProductOfferingQualification`, `/checkProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF679 `queryProductOfferingQualification` | `sales_cpq_cart.offering_qualification` | `/queryProductOfferingQualification`, `/queryProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF645 `checkServiceQualification` | `sales_cpq_cart.offering_qualification` | `/checkServiceQualification`, `/checkServiceQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF645 `queryServiceQualification` | `sales_cpq_cart.offering_qualification` | `/queryServiceQualification`, `/queryServiceQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF680 `queryProductRecommendation` | `sales_cpq_cart.recommendation_usage` | `/queryProductRecommendation`, `/queryProductRecommendation/{id}` | `id`, `href`, `description`, `instantSyncRecommendation`, `name`, `recommendationType`, `category`, `channel` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF648 `quote` | `sales_cpq_cart.quote` | `/quote`, `/quote/{id}` | `id`, `href`, `category`, `description`, `effectiveQuoteCompletionDate`, `expectedFulfillmentStartDate`, `expectedQuoteCompletionDate`, `externalId` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF663 `shoppingCart` | `sales_cpq_cart.shopping_cart` | `/shoppingCart`, `/shoppingCart/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF699 `salesLead` | `sales_cpq_cart.sales_opportunity` | `/salesLead`, `/salesLead/{id}` | `id`, `href`, `creationDate`, `description`, `name`, `rating`, `referredDate`, `statusChangeDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF668 `partnership` | `sales_cpq_cart.sales_opportunity` | `/partnership`, `/partnership/{id}` | `id`, `href`, `description`, `name`, `partner`, `specification`, `@baseType`, `@schemaLocation` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF668 `partnershipSpecification` | `sales_cpq_cart.sales_opportunity` | `/partnershipSpecification`, `/partnershipSpecification/{id}` | `id`, `href`, `description`, `name`, `roleSpecification`, `@baseType`, `@schemaLocation`, `@type` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF651 `agreement` | `sales_cpq_cart.sales_opportunity` | `/agreement`, `/agreement/{id}` | `id`, `href`, `agreementType`, `description`, `documentNumber`, `initialDate`, `name`, `statementOfIntent` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF651 `agreementSpecification` | `sales_cpq_cart.sales_opportunity` | `/agreementSpecification`, `/agreementSpecification/{id}` | `id`, `href`, `description`, `isBundle`, `lastUpdate`, `lifecycleStatus`, `name`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF622 `cancelProductOrder` | `sales_cpq_cart.sales_opportunity` | `/cancelProductOrder`, `/cancelProductOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `productOrder` | `sales_cpq_cart.sales_opportunity` | `/productOrder`, `/productOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `appliedCustomerBillingRate` | `sales_cpq_cart.sales_opportunity` | `/appliedCustomerBillingRate`, `/appliedCustomerBillingRate/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `billCycle` | `sales_cpq_cart.sales_opportunity` | `/billCycle`, `/billCycle/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBill` | `sales_cpq_cart.sales_opportunity` | `/customerBill`, `/customerBill/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBillOnDemand` | `sales_cpq_cart.sales_opportunity` | `/customerBillOnDemand`, `/customerBillOnDemand/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF736 `partyRevSharingAlgorithm` | `sales_cpq_cart.commission_trigger_context` | `/partyRevSharingAlgorithm`, `/partyRevSharingAlgorithm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF737 `partyRevSharingReport` | `sales_cpq_cart.commission_trigger_context` | `/partyRevSharingReport`, `/partyRevSharingReport/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF738 `partyRevSharingModel` | `sales_cpq_cart.sales_opportunity` | `/partyRevSharingModel`, `/partyRevSharingModel/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `sales_cpq_cart.recommendation_usage`, `sales_cpq_cart.event_outbox` |

## Event Contract Baseline

Events are registered in `sales_cpq_cart.event_contract` using `sales_cpq_cart.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `sales_cpq_cart.sales_opportunity` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.channel_attribution` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.commission_trigger_context` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.offering_qualification` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.recommendation_usage` | internal | operational_telemetry | standard |
| `sales_cpq_cart.quote` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.quote_item_snapshot` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.shopping_cart` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.cart_item_snapshot` | internal | domain_lifecycle | standard |
| `sales_cpq_cart.event_outbox` | internal | operational_telemetry | standard |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_bss_commercial/V008__refine_sales_cpq_cart_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |
