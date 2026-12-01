# Learning Practice: Enhancing Testing with Large Language Models

**Application:** North Vacation Booking  
**Purpose:** Use an LLM to develop test ideas, evaluate its output, and produce human-reviewed test cases.

> **AI transparency:** AI was used to help generate and organize test ideas, draft prompts, and improve the wording of this document. The requirements and calculations were reviewed against the assignment specification. The tester remains responsible for the final test decisions.

---

## Step 1: Create Your Own Test Ideas

These initial ideas were created from the stated requirements before considering AI-generated suggestions.

| ID | Requirement | Input or Action | Expected Result |
|---|---|---|---|
| H-01 | Reservations must be 1–31 nights | Book an available stay from December 10 to December 11 (1 night). | The reservation is accepted and the base price plus cleaning fee is $250. |
| H-02 | Reservations must be 1–31 nights | Try to book from December 10 to January 11 (32 nights). | The booking is rejected with an invalid-booking error. |
| H-03 | Reservations must include 1–12 guests | Try to book an available 2-night stay for 13 guests. | The booking is rejected with an invalid-booking error. |
| H-04 | Guests over five cost an additional $25 per guest per night | Book an available 2-night stay for 6 guests. | Price is $400 room cost + $50 cleaning + $50 extra-guest cost = **$500**. |
| H-05 | Checkout date is not a reserved night | Book December 10 through December 12, then check availability for December 12. | The first reservation is for December 10 and 11 only; December 12 is not reserved by that booking. |

---

## Step 2: Use a General Prompt

### General prompt

```text
Create tests for a vacation booking application.
```

### Complete LLM response

Here are some test ideas for a vacation booking application:

1. **Successful booking:** Enter valid dates and guest information and confirm that the reservation is created.
2. **Invalid dates:** Try entering an invalid check-in or checkout date and verify that an error appears.
3. **Guest limit:** Enter too many guests and verify that the application prevents the booking.
4. **Price calculation:** Select a reservation and verify that the total price is calculated correctly.
5. **Unavailable dates:** Try booking dates that are already reserved and verify that the application does not allow the booking.
6. **Missing information:** Submit the booking form with required fields empty and verify that validation messages appear.
7. **Checkout date:** Verify that the checkout date is handled correctly when calculating the reservation.
8. **Confirmation:** Complete a booking and verify that a confirmation is displayed.

### Response evaluation

| AI-Generated Idea | Classification | Explanation |
|---|---|---|
| Successful booking | Useful but vague | It identifies an important scenario, but does not state valid date limits, guest limits, or an expected price. |
| Invalid dates | Useful but vague | It does not specify equal dates, reversed dates, or the required error behavior. |
| Guest limit | Useful but vague | It does not identify the valid range of 1–12 guests or test the boundary values. |
| Price calculation | Useful but vague | It does not include the $200 nightly rate, $50 cleaning fee, or additional guest charge. |
| Unavailable dates | Useful | It identifies an important requirement, but should specify that an unavailable booking produces an unavailable error. |
| Missing information | Unsupported by the supplied requirements | The assignment does not identify form fields or say which fields are required beyond booking information. This could be tested if confirmed by the application requirements. |
| Checkout date | Useful but vague | It does not explain that checkout is not counted as a reserved night. |
| Confirmation | Unsupported by the supplied requirements | The requirements do not specify a confirmation message or confirmation screen. |

### Review summary

The general response gives a reasonable starting list, but most ideas do not contain measurable inputs or expected results. It also introduces details such as required form fields and confirmation behavior that are not explicitly stated in the supplied requirements.

---

## Step 3: Create a Contextual Prompt

### Contextual prompt

```text
Act as an experienced software tester helping design tests for North Vacation Booking.

TASK
Create 12 specific test cases for the North Vacation Booking application. Focus on functional testing, boundary-value analysis, invalid inputs, date handling, pricing calculations, and reservation availability.

APPLICATION REQUIREMENTS
1. A reservation must be between 1 and 31 nights.
2. A reservation must include between 1 and 12 guests.
3. The room price is $200 per night.
4. Each valid reservation includes a one-time $50 cleaning fee.
5. Each guest over five costs an additional $25 per night.
6. Check-in must occur before checkout.
7. The checkout date is not counted as a reserved night.
8. All requested nights must be available.
9. Invalid booking information produces an error.
10. Unavailable dates produce an unavailable error.

TESTING INSTRUCTIONS
- Include normal, minimum-boundary, maximum-boundary, and invalid-boundary cases.
- Include check-in equal to checkout and checkout earlier than check-in.
- Include pricing tests for five guests and six guests.
- Include a test proving that checkout day is not reserved.
- Include an unavailable-night scenario.
- State the exact inputs and expected result for every test.
- Show the pricing calculation when testing price.
- Do not invent requirements, error messages, policies, or application behavior that are not listed above.
- If a detail is not specified, identify it as needing clarification instead of guessing.
- Assume dates used in a test are available unless the test specifically checks unavailable dates.
- Do not assume a reservation is successfully saved unless the stated requirements support that result.

OUTPUT FORMAT
Return a Markdown table with these columns:
Test ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Notes

Create exactly 12 test ideas. Make expected results specific and measurable.
```

### Complete contextual response

| Test ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Notes |
|---|---|---|---|---|---|
| AI-01 | Minimum stay is 1 night | Requested night is available | Check-in Dec 10; checkout Dec 11; 1 guest | Valid booking information. Price: $200 + $50 = **$250**. | Minimum boundary |
| AI-02 | Maximum stay is 31 nights | All 31 requested nights are available | Check-in Dec 1; checkout Jan 1; 1 guest | Valid booking information. Price: 31 × $200 + $50 = **$6,250**. | Maximum boundary |
| AI-03 | Stay cannot exceed 31 nights | Dates are valid calendar dates | Check-in Dec 1; checkout Jan 2; 1 guest | Invalid-booking error because the stay is 32 nights. | Invalid boundary |
| AI-04 | Guest minimum is 1 | Requested night is available | 1-night stay; 1 guest | Valid guest count. Price: $200 + $50 = **$250**. | Minimum boundary |
| AI-05 | Guest maximum is 12 | Requested night is available | 1-night stay; 12 guests | Valid guest count. Price: $200 + $50 + (7 × $25) = **$425**. | Maximum boundary |
| AI-06 | Guest count cannot exceed 12 | Dates are available | 1-night stay; 13 guests | Invalid-booking error. | Invalid boundary |
| AI-07 | Additional charge begins above 5 guests | Two requested nights are available | 2-night stay; 5 guests | Price: 2 × $200 + $50 = **$450**. | No extra guest charge |
| AI-08 | Each guest over five costs $25 per night | Two requested nights are available | 2-night stay; 6 guests | Price: 2 × $200 + $50 + (1 × $25 × 2) = **$500**. | Extra guest charge |
| AI-09 | Check-in must be before checkout | Valid calendar dates | Check-in and checkout are both Dec 10 | Invalid-booking error. | Equal dates |
| AI-10 | Check-in must be before checkout | Valid calendar dates | Check-in Dec 12; checkout Dec 10 | Invalid-booking error. | Reversed dates |
| AI-11 | Checkout date is not a reserved night | Dec 10 and Dec 11 are available | Book Dec 10 through Dec 12 | The stay contains 2 nights: Dec 10 and Dec 11. Dec 12 is not included as a reserved night. | Checkout boundary |
| AI-12 | All requested nights must be available | At least one requested night is unavailable | Attempt a 2-night stay where the second night is unavailable | Unavailable error. | Availability |

### Human review of the contextual response

The response covers the main numerical boundaries, date validation, pricing, and availability requirements. The calculations were checked manually:

- One night, one guest: $200 + $50 = **$250**.
- Thirty-one nights, one guest: (31 × $200) + $50 = **$6,250**.
- One night, twelve guests: $200 + $50 + (7 × $25) = **$425**.
- Two nights, five guests: (2 × $200) + $50 = **$450**.
- Two nights, six guests: (2 × $200) + $50 + (1 × $25 × 2) = **$500**.

The response does not invent exact error-message wording. It uses the required error categories instead.

---

## Step 4: Evaluate the Contextual Response

| AI-Generated Idea | Decision | Reason | Required Correction |
|---|---|---|---|
| AI-01: 1-night stay | Accept | Correct minimum stay and price calculation. | None. |
| AI-02: 31-night stay | Accept | Correct maximum stay and price calculation. | None. |
| AI-03: 32-night stay | Accept | Correctly tests the upper invalid boundary. | None. |
| AI-04: 1 guest | Accept | Correct minimum guest count and price. | None. |
| AI-05: 12 guests | Accept | Correct maximum guest count and additional guest calculation. | None. |
| AI-06: 13 guests | Accept | Correctly tests the invalid guest boundary. | None. |
| AI-07: 5 guests | Accept | Correctly confirms there is no extra guest charge for five guests. | None. |
| AI-08: 6 guests | Accept | Correctly applies the additional $25 per night for the sixth guest. | None. |
| AI-09: Equal dates | Accept | Check-in does not occur before checkout, so the booking is invalid. | None. |
| AI-10: Reversed dates | Accept | Checkout occurs before check-in, so the booking is invalid. | None. |
| AI-11: Checkout date | Accept | Correctly identifies that checkout is not a reserved night. | Verify the next day's availability through a separate booking or availability check. |
| AI-12: Unavailable night | Accept | Correctly distinguishes an unavailable error from invalid booking information. | Confirm the test setup marks at least one requested night unavailable. |

### Additional review

All 12 ideas are consistent with the supplied requirements. The test environment must be prepared correctly: dates described as available must actually be available, and the unavailable-date test must contain at least one unavailable requested night.

One detail still requiring clarification is whether a failed booking must leave the reservation database unchanged. That is a useful data-integrity check, but the supplied requirements do not explicitly describe database behavior.

---

## Step 5: Compare the Prompts

| Comparison | General Prompt | Contextual Prompt |
|---|---|---|
| Detail | Broad suggestions | Specific test inputs and expected results |
| Requirements | Not provided | All 10 requirements included |
| Pricing | No calculations | Exact pricing calculations |
| Boundaries | Not identified | Minimum, maximum, and invalid boundaries |
| Date handling | General mention | Equal, reversed, and checkout-date cases |
| Availability | General mention | Specific unavailable-night scenario |
| Unsupported assumptions | Introduced confirmation and form-field behavior | Instructed not to invent unsupported requirements |

### Comparison questions

**1. Which prompt produced more useful test ideas?**

The contextual prompt produced more useful test ideas because it included the application requirements, specific testing risks, and a required output format.

**2. How did adding requirements change the response?**

Adding the requirements made the response more specific by including exact guest limits, reservation lengths, pricing calculations, date rules, and availability checks.

**3. One weakness found in the general response:**

The general response did not include exact boundary values or expected pricing calculations, making several suggestions difficult to execute as actual test cases.

**4. One weakness that remained in the contextual response:**

The contextual response did not explicitly test whether a failed booking leaves the reservation data unchanged. This behavior should be confirmed with the application requirements before being treated as a required test.

**5. One test idea the LLM suggested that I had not considered:**

Testing a reservation for the maximum of 12 guests helped identify the importance of checking the upper guest boundary and its pricing calculation.

**6. One test idea I created that the LLM missed:**

My original idea specifically checked whether the checkout date becomes available for another reservation. The AI mentioned that checkout is not reserved, but did not fully describe checking the next reservation.

---

## Step 6: Create the Final Test Cases

The following test cases combine the original human-generated ideas with the useful AI suggestions. The inputs and expected results have been reviewed against the assignment requirements.

| Test Case ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
|---|---|---|---|---|---|
| TC-01 | Reservation must be at least 1 night | Dec 10 is available | Check-in Dec 10; checkout Dec 11; 1 guest | Booking is valid. Total: **$250**. | Human-generated |
| TC-02 | Reservation cannot exceed 31 nights | All requested nights are available | Check-in Dec 1; checkout Jan 2; 1 guest | 32-night reservation is rejected with an invalid-booking error. | AI-generated and verified |
| TC-03 | Reservation must include 1–12 guests | One-night stay is available | Enter 13 guests | Booking is rejected with an invalid-booking error. | Human-generated |
| TC-04 | Additional guest charge applies above five guests | Two requested nights are available | Check-in Dec 10; checkout Dec 12; 6 guests | Total: (2 × $200) + $50 + (1 × $25 × 2) = **$500**. | AI-generated and verified |
| TC-05 | Check-in must occur before checkout | Dates are valid calendar dates | Check-in Dec 12; checkout Dec 10 | Booking is rejected with an invalid-booking error. | AI-generated and verified |
| TC-06 | Checkout date is not counted as a reserved night | Dec 10–12 are available | Book Dec 10 through Dec 12; then check Dec 12 availability | Only Dec 10 and Dec 11 are reserved by the first booking. Dec 12 is not included in that reservation. | Human-generated |
| TC-07 | All requested nights must be available | One night in the requested range is already unavailable | Attempt a 2-night booking that includes the unavailable night | Booking produces an unavailable error. | AI-generated and verified |
| TC-08 | Maximum guest count is 12 | One-night stay is available | Enter 12 guests | Guest count is valid. Total: $200 + $50 + (7 × $25) = **$425**. | AI-generated and verified |

### Pricing formula used to verify the test cases

For a valid reservation:

**Total = (Number of nights × $200) + $50 + (Number of guests over 5 × $25 × Number of nights)**

The additional guest count is zero when the reservation has five or fewer guests.

---

## Step 7: Reflect on Human and AI Responsibilities

### 1. What did the LLM help you complete more quickly?

The LLM helped me brainstorm test scenarios, organize the test ideas into a table, and identify boundary-value tests for reservation dates, guest limits, and pricing.

### 2. What information did the LLM misunderstand, overlook, or invent?

The general prompt produced vague test ideas and included confirmation and required-form-field behavior that was not specified in the requirements. The contextual response was more accurate, although I still needed to consider whether a failed booking should affect stored reservation data.

### 3. What knowledge did you need to evaluate its response?

I needed to understand the application's booking requirements, boundary-value testing, date calculations, and pricing formula. I also needed to distinguish invalid booking information from unavailable dates.

### 4. What could happen if a tester used the response without reviewing it?

A tester could accept incorrect pricing calculations, overlook important boundary cases, or test behavior that the application was never required to support. This could result in missed defects and inaccurate test results.

### 5. Which testing decisions should remain the responsibility of the tester?

The tester should remain responsible for deciding whether test cases match the actual requirements, checking expected results, verifying calculations, identifying missing scenarios, and deciding whether AI-generated suggestions should be accepted, revised, or rejected.

---

## Conclusion

Using an LLM can make test design faster and help identify additional scenarios. However, the quality of the response depends on the instructions and context provided. The general prompt produced broad suggestions, while the contextual prompt generated more detailed and measurable test cases. Human review was still necessary to verify calculations, check requirements, and identify missing testing considerations.

AI should support the tester's work rather than replace the tester's judgment.

---

## AI Transparency

AI was used to help create test ideas, draft prompts, organize the responses, and clean up the wording of this file. The test cases and pricing calculations were reviewed against the North Vacation Booking requirements. The tester is responsible for verifying the final work.
