# SAP-ALV-Sample-Report_Sales-Document-flow
SAP ALV Sample Report_Sales Document flow, sales order,delivery order,invoice and related purchase order if it has


<img width="802" height="447" alt="image" src="https://github.com/user-attachments/assets/eb438cf6-9ecd-4650-9bd4-0ddc570cc992" />
<img width="1652" height="367" alt="image" src="https://github.com/user-attachments/assets/115db3d6-90ba-4c95-a390-4f5afb9f670f" />
<img width="872" height="403" alt="image" src="https://github.com/user-attachments/assets/b0668003-4c5e-4eb6-a349-7a926ff3ad2f" />

REPORT  zsdr_025a.

INCLUDE zsdr_025a_top.
*INCLUDE zsdr_025_top.

INCLUDE zsdr_025a_sel.
*INCLUDE zsdr_025_sel.

INCLUDE zsdr_025a_f01.
*INCLUDE zsdr_025_f01.

AT SELECTION-SCREEN ON so_vkorg.
* Check sales org.
  PERFORM check_sales_org.

*-----------------------------------------------------------------------------------
*  S T A R T - O F - S E L E C T I O N
*-----------------------------------------------------------------------------------
START-OF-SELECTION.

  PERFORM frm_execute.
