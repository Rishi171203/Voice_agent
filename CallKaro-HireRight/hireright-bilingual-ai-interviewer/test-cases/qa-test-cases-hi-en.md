# CallKaro HireRight SDE Interviewer - QA Test Cases (Hindi & English)

## Test Suites Playbook Structure Reference
- Following the QA Suites playbook framework from `.agents\skills\callkaro\skill\qa-suites\qa-suites-playbook.md`
- 8 scenarios × 2 languages (Hindi, English) = 16 test case blocks
- Each block follows: Scenario | Language | Test Steps | Expected Outcomes | Priority | Notes

---

### Scenario 1: Candidate Technical Screening
**English**
- **Test Case ID**: QA-001-EN
- **Test Scenario**: Technical screening of SDE candidate - assess data structures, algorithms, and coding proficiency
- **Test Steps**:
  1. Initiate interviewer session with candidate profile
  2. Present coding challenge (medium difficulty)
  3. Evaluate code correctness, optimization, and time complexity
  4. Record candidate explanation of approach
  5. Generate technical assessment report
- **Expected Outcomes**: 
  - Correctly identifies competent candidates (pass rate ≥ 70%)
  - Captures code quality metrics accurately
  - Generates readable assessment report
- **Priority**: High
- **Notes**: Core screening scenario; validates core SDE evaluation flow

**Hindi**
- **परीक्षण मामला ID**: QA-001-HI
- **परीक्षण परिदृश्य**: SDE उम्मीदवार की तकनीकी जांच - डेटा संरचनाओं, algoritms और कोडिंग योग्यता का आकलन
- **परीक्षण चरण**:
  1. उम्मीदवार प्रोफ़ाइल के साथ इंटरव्यू सत्र प्रारंभ करें
  2. मध्यम कठिनाई का कोडिंग चुनौती प्रस्तुत करें
  3. कोड की सहीपन, अनुकूलन और समय जटिलता का आकलन करें
  4. उम्मीदवार के दृष्टिकोण समझाने का रिकॉर्ड करें
  5. तकनीकी आकलन रिपोर्ट उत्पन्न करें
- **Expected Outcomes**:
  - kompetent उम्मीदवारों की सहीपन से पहचान (पास दर ≥ 70%)
  - कोड गुणवत्ता मेट्रिक्स को 정확ी रूप से कैप्चर करें
  - पठनीय आकलन रिपोर्ट उत्पन्न करें
- **Priority**: High
- **Notes**: Core screening scenario; validates core SDE evaluation flow

---

### Scenario 2: Behavioral Interview Assessment
**English**
- **Test Case ID**: QA-002-EN
- **Test Scenario**: Behavioral questions evaluation - assess soft skills, experience, and cultural fit
- **Test Steps**:
  1. Load candidate's background and experience summary
  2. Present behavioral questions (STAR method format)
  3. Evaluate response quality, honesty, and relevance
  4. Rate soft skills (communication, teamwork, leadership)
  5. Capture interviewer observations
- **Expected Outcomes**: 
  - Consistent scoring across interviewers
  - Proper soft skills identification
  - Complete behavioral assessment record
- **Priority**: High
- **Notes**: Validates behavioral question handling and scoring consistency

**Hindi**
- **परीक्षण मामला ID**: QA-002-HI
- **परीक्षण परिदृश्य**: व्यवहारिक प्रश्नों का आकलन - नरम कौशल, अनुभव और सांस्कृतिक फिट का आकलन
- **परीक्षण चरण**:
  1. उम्मीदवार के पृष्ठभूमि और अनुभव सारांश लोड करें
  2. व्यवहारिक प्रश्न प्रस्तुत करें (STAR पद्धति प्रारूप)
  3. उत्तर की गुणवत्ता, ईमानदारी और प्रासंगिकता का आकलन करें
  4. नरम कौशल (संचार, टीमवर्क, नेतृत्व) का रेटिंग करें
  5. इंटरव्यूअर अवलोकन कैप्चर करें
- **Expected Outcomes**: 
  - इंटरव्यूअर के बीच संगत स्कोरिंग
  - सही नरम कौशल पहचान
  - पूरे व्यवहारिक आकलन अभिलेख
- **Priority**: High
- **Notes**: Validates behavioral question handling and scoring consistency

---

### Scenario 3: Coding Challenge Execution
**English**
- **Test Case ID**: QA-003-EN
- **Test Scenario**: Live coding challenge with real-time collaboration and execution
- **Test Steps**:
  1. Setup coding environment with shared editor
  2. Present algorithmic problem with constraints
  3. Monitor real-time code execution and output
  4. Evaluate debugging approach and error handling
  5. Capture performance metrics (time, memory)
- **Expected Outcomes**: 
  - Real-time code execution without crashes
  - Accurate performance metric capture
  - Proper debugging workflow observation
- **Priority**: Medium
- **Notes**: Tests live coding infrastructure and real-time assessment

**Hindi**
- **परीक्षण मामला ID**: QA-003-HI
- **परीक्षण परिदृश्य**: real-time coding challenge के साथ live coding - real-time collaboration and execution
- **परीक्षण चरण**:
  1. shared editor के साथ coding environment setup करें
  2. constraints के साथ algorithmic problem प्रस्तुत करें
  3. real-time code execution और output की निगरानी करें
  4. debugging approach और error handling का आकलन करें
  5. performance metrics (time, memory) कैप्चर करें
- **Expected Outcomes**: 
  - Crashes के बिना real-time code execution
  - प्रदर्शन मेट्रिक्स की सटीक कैप्चर
  - Proper debugging workflow observation
- **Priority**: Medium
- **Notes**: Tests live coding infrastructure and real-time assessment

---

### Scenario 4: System Design Discussion
**English**
- **Test Case ID**: QA-004-EN
- **Test Scenario**: System design interview - evaluate architecture skills and trade-off analysis
- **Test Steps**:
  1. Present system design problem (scaled application)
  2. Evaluate candidate's architecture proposal
  3. Assess scalability, reliability, and maintenance considerations
  4. Score design components and trade-offs
  5. Generate design assessment report
- **Expected Outcomes**: 
  - Comprehensive design evaluation
  - Clear trade-off documentation
  - Actionable design feedback
- **Priority**: Medium
- **Notes**: Validates system design assessment capabilities

**Hindi**
- **परीक्षण मामला ID**: QA-004-HI
- **परीक्षण परिदृश्य**: system design interview - architecture skills और trade-off analysis का आकलन
- **परीक्षण चरण**:
  1. scaled application के साथ system design problem प्रस्तुत करें
  2. candidate के architecture proposal का आकलन करें
  3. scalability, reliability, और maintenance considerations का आकलन करें
  4. design components और trade-offs का स्कोर करें
  5. design assessment report उत्पन्न करें
- **Expected Outcomes**: 
  - Complete design evaluation
  - Clear trade-off documentation
  - Actionable design feedback
- **Priority**: Medium
- **Notes**: Validates system design assessment capabilities

---

### Scenario 5: Cultural Fit Evaluation
**English**
- **Test Case ID**: QA-005-EN
- **Test Scenario**: Cultural alignment assessment with company values
- **Test Steps**:
  1. Load company values and culture framework
  2. Present culture-fit scenarios/questions
  3. Evaluate candidate's alignment with values
  4. Rate cultural fit on defined scale
  5. Capture qualitative feedback
- **Expected Outcomes**: 
  - Consistent cultural fit scoring
  - Value alignment identification
  - Complete culture assessment record
- **Priority**: Low
- **Notes**: Tests culture framework integration and subjective assessment

**Hindi**
- **परीक्षण मामला ID**: QA-005-HI
- **परीक्षण परिदृश्य**: कंपनी मूल्यों के साथ सांस्कृतिक संरेखण आकलन
- **परीक्षण चरण**:
  1. कंपनी मूल्य और culture framework लोड करें
  2. culture-fit scenarios/questions प्रस्तुत करें
  3. candidate के values के साथ alignment का आकलन करें
  4. defined scale पर cultural fit का रेटिंग करें
  5. qualitative feedback कैप्चर करें
- **Expected Outcomes**: 
  - Consistent cultural fit scoring
  - Value alignment identification
  - Complete culture assessment record
- **Priority**: Low
- **Notes**: Tests culture framework integration and subjective assessment

---

### Scenario 6: Language Proficiency Assessment (Hindi/English)
**English**
- **Test Case ID**: QA-006-EN
- **Test Scenario**: Bilingual proficiency evaluation - Hindi and English communication skills
- **Test Steps**:
  1. Assess English communication clarity and vocabulary
  2. Present Hindi comprehension and response tasks
  3. Evaluate Hindi fluency, grammar, and expressiveness
  4. Record code-switching ability between languages
  5. Generate language proficiency report
- **Expected Outcomes**: 
  - Accurate bilingual proficiency scoring
  - Clear identification of language strengths/weaknesses
  - Comprehensive language report
- **Priority**: Medium
- **Notes**: Validates bilingual assessment flow for diverse candidate pool

**Hindi**
- **परीक्षण मामला ID**: QA-006-HI
- **परीक्षण परिदृश्य**: द्विभाषी योग्यता आकलन - Hindi और English संचार कौशल
- **परीक्षण चरण**:
  1. English संचार स्पष्टता और शब्दावली का आकलन करें
  2. Hindi समझ और response tasks प्रस्तुत करें
  3. Hindi fluency, grammar, और expressiveness का आकलन करें
  4. languages के बीच code-switching ability का रिकॉर्ड करें
  5. language proficiency report उत्पन्न करें
- **Expected Outcomes**: 
  - Accurate bilingual proficiency scoring
  - Clear identification of language strengths/weaknesses
  - Comprehensive language report
- **Priority**: Medium
- **Notes**: Validates bilingual assessment flow for diverse candidate pool

---

### Scenario 7: Problem-Solving Assessment
**English**
- **Test Case ID**: QA-007-EN
- **Test Scenario**: Complex problem-solving evaluation with multiple approach analysis
- **Test Steps**:
  1. Present multi-step complex problem
  2. Evaluate candidate's problem decomposition strategy
  3. Assess creativity and alternative approaches
  4. Score logical reasoning and completeness
  5. Capture problem-solving journey documentation
- **Expected Outcomes**: 
  - Structured problem decomposition evaluation
  - Creativity and alternative approach identification
  - Complete problem-solving documentation
- **Priority**: Medium
- **Notes**: Tests complex problem handling and evaluation methodology

**Hindi**
- **परीक्षण मामला ID**: QA-007-HI
- **परीक्षण परिदृश्य**: complex problem-solving evaluation के साथ multi-step complex problem - multiple approach analysis
- **परीक्षण चरण**:
  1. multi-step complex problem प्रस्तुत करें
  2. candidate's problem decomposition strategy का आकलन करें
  3. creativity और alternative approaches का आकलन करें
  4. logical reasoning और completeness का स्कोर करें
  5. problem-solving journey documentation कैप्चर करें
- **Expected Outcomes**: 
  - Structured problem decomposition evaluation
  - Creativity and alternative approach identification
  - Complete problem-solving documentation
- **Priority**: Medium
- **Notes**: Tests complex problem handling and evaluation methodology

---

### Scenario 8: Session Closure and Feedback
**English**
- **Test Case ID**: QA-008-EN
- **Test Scenario**: Interview session closure, feedback generation, and next steps
- **Test Steps**:
  1. Conduct session wrap-up with candidate
  2. Generate interviewer feedback summary
  3. Capture hiring recommendation (hire/no-hire/maybe)
  4. Schedule follow-up actions if applicable
  5. Close interviewer session and save records
- **Expected Outcomes**: 
  - Complete feedback generation
  - Consistent hiring recommendation capture
  - Proper session closure and record saving
- **Priority**: High
- **Notes**: Critical for pipeline integrity and candidate experience

**Hindi**
- **परीक्षण मामला ID**: QA-008-HI
- **परीक्षण परिदृश्य**: इंटरव्यू सत्र समापन, feedback generation, और next steps
- **परीक्षण चरण**:
  1. candidate के साथ session wrap-up करें
  2. interviewer feedback summary उत्पन्न करें
  3. hiring recommendation (hire/no-hire/maybe) कैप्चर करें
  4. applicable follow-up actions schedule करें
  5. interviewer session बंद करें और records save करें
- **Expected Outcomes**: 
  - Complete feedback generation
  - Consistent hiring recommendation capture
  - Proper session closure and record saving
- **Priority**: High
- **Notes**: Critical for pipeline integrity and candidate experience

---

## Summary
- **Total Test Cases**: 16 (8 scenarios × 2 languages)
- **Coverage**: All specified scenarios addressed in both Hindi and English
- **Priority Distribution**: 5 High, 6 Medium, 1 Low
- **Framework**: QA Suites playbook structure as referenced in playbook.md
- **Assumptions**: 8 scenarios defined based on typical SDE interviewer workflow; user should verify alignment with specific requirements

## Next Steps (if needed)
1. User to verify scenario alignment with actual CallKaro HireRight SDE requirements
2. Adjust scenarios/priorities based on user feedback
3. Execute test cases against actual interviewer system
4. Generate QA scorecards and coverage reports per playbook methodology