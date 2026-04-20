# 📘 Procure-to-Pay (P2P) – SAP MM Project

## 📌 Project Overview
This project demonstrates the complete **Procure-to-Pay (P2P)** cycle in SAP ERP using the **Materials Management (MM)** module integrated with **Financial Accounting (FI)**.

The P2P process covers all stages from identifying procurement needs to final vendor payment, ensuring efficiency, transparency, and accurate financial tracking.

---

## 🎯 Objectives
- Understand end-to-end P2P cycle in SAP  
- Execute procurement transactions using SAP MM  
- Integrate SAP MM with FI for accounting  
- Implement three-way matching (PO–GR–Invoice)  
- Ensure auditability and compliance  

---

## 🔄 P2P Process Flow

1. **Purchase Requisition (PR)** – Requirement identification  
2. **Request for Quotation (RFQ)** – Vendor quotation process  
3. **Purchase Order (PO)** – Order placement  
4. **Goods Receipt (GR)** – Material receipt and stock update  
5. **Invoice Verification (MIRO)** – Invoice validation  
6. **Payment Processing (FI)** – Vendor payment  

---

## 🏗️ SAP Modules Used
- **SAP MM (Materials Management)** – Procurement operations  
- **SAP FI (Financial Accounting)** – Invoice & payment processing  

---

## 🧩 Key Features
- ✅ End-to-end procurement lifecycle  
- ✅ Real-time inventory updates  
- ✅ Three-way matching (PO–GR–Invoice)  
- ✅ Automated financial postings  
- ✅ Vendor evaluation system  
- ✅ Complete audit trail  

---

## 🏢 Organizational Structure
- Company Code  
- Plant  
- Storage Location  
- Purchase Organization  
- Purchase Group  

---

## 📊 Master Data
- Material Master  
- Vendor Master  
- Purchasing Info Record  

---

## ⚙️ Important SAP T-Codes

| Process Step | T-Code |
|--------------|--------|
| Create PR | ME51N |
| Create RFQ | ME41 |
| Create PO | ME21N |
| Goods Receipt | MIGO |
| Invoice Verification | MIRO |
| Payment Processing | F110 |

---

## 🔗 Integration with SAP FI
- **Goods Receipt (GR):**  
  Debit → Stock Account  
  Credit → GR/IR Account  

- **Invoice Posting:**  
  Debit → GR/IR Account  
  Credit → Vendor Account  

- **Payment:**  
  Debit → Vendor Account  
  Credit → Bank Account  

---

## 🚀 Future Enhancements
- Integration with SAP Ariba  
- AI-based vendor selection  
- Cloud deployment (SAP S/4HANA)  
- Advanced analytics dashboard  

---

## 👨‍💻 Author Information
- **Name:** Aashish Mahto  
- **Roll Number:** 2306083  
- **Branch:** Information Technology  
- **Course:** SAP ABAP Developer  
- **Specialization:** Supply Chain & Procurement (P2P Domain)  
---

## 📌 Conclusion
This project provides a comprehensive understanding of the SAP Procure-to-Pay cycle, highlighting the integration between procurement and finance to ensure efficiency, accuracy, and control in business operations.

---
