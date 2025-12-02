## 1. Revisit Requirements

### 1.1 Requirements we will cover for Final Delivery

| Req. ID | Requirement Summary | Priority |
|---------|----------------------|----------|
| FR-01 | User login & authentication | High |
| FR-02 | ... | ... | ... | ... |

---

### 1.1.1 Overview of the Requirements

| Req. ID | Requirement Summary | Priority | Current Status (Done / In Progress / Not Started) |
|---------|----------------------|----------|---------------------------------------------------|
| FR-01 | User login & authentication | High | Done |
| FR-02 | ... | ... | ... |

## 1.2. Addressing Plan

---

## 2. Acceptance Test Planning

### 2.1 Acceptance Testing Strategy
Describe the approach:

- Scenario-based testing  
- End-to-end workflow tests  
- Stakeholder-driven acceptance sessions  
- Mapping acceptance tests to SRS  
- Usability validation through user feedback  

---

### 2.2 Acceptance Criteria

| User Story / Requirement | Acceptance Criteria | Tested By | Status |
|--------------------------|----------------------|-----------|--------|
| US-03 | - Given… When… Then… <br> - UI elements visible <br> - Data saved correctly | Stakeholder / Team | Pending |
| ... | ... | ... | ... |

---

### 2.3 Acceptance Test Scenarios (Gherkin Examples)

**Scenario:** User filters items by price  
**Given** the user is logged in  
**When** they apply a price filter  
**Then** items within that range are displayed  
**And** response time is <2 seconds  

---

### 2.4 Traceability to SRS Requirements

| Acceptance Test ID | Related Requirement(s) | Coverage Level |
|---------------------|------------------------|----------------|
| AT-02 | FR-04 Search | Full |
| ... | ... | ... |

---

## 3. Current Standards Compliance Status

### 3.1 Compliance Summary Table

| Standard / Guideline | Current Status | Evidence | Gaps | Plan |
|----------------------|----------------|----------|-------|------|
| WCAG 2.1 AA | Partial | Contrast checks passed | Keyboard navigation missing | Implement by Week 11 |
| W3C HTML/CSS | Compliant | Validator results | — | — |
| Data Protection | Partial | Basic encryption | No privacy policy finalized | Add in Week 10 |
| Ethics | Partial | Bias mitigation in progress | Needs review | Week 11 |

---

### 3.2 Plan to Ensure Full Compliance

- Add alt-text and aria-labels  
- Implement keyboard navigation  
- Validate code using W3C validators  
- Finalize Privacy Policy & Data Minimization approach  
- Conduct final compliance audit before delivery  

---

## 4. User Experience (UX) Assessment

### 4.1 Summary of User/Stakeholder & Instructor Feedback

| Source | Feedback Summary | Impact (High/Med/Low) | Planned Change |
|--------|------------------|------------------------|-----------------|
| Instructor | Example: “Filter labels unclear” | High | Redesign filter panel |
| Demo Users | “Loading feels slow” | Medium | Add skeleton loading UI |
| ... | ... | ... | ... |

---

### 4.2 UX Issues Identified

- Confusing navigation  
- Inconsistent button styles  
- No loading indicators  
- Mobile version layout issues  
- Limited feedback after actions  

---

### 4.3 UX Improvement Plan

| UX Goal | Planned Solution | Deadline | Owner |
|---------|-------------------|-----------|--------|
| Faster perceived performance | Add skeleton loaders | Week 10 | NAME |
| Clearer filter UI | Add icons + consistent layout | Week 11 | NAME |
| Better mobile usability | Responsive fix for 375px width | Week 12 | NAME |

---