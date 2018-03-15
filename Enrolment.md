* Create a new MembershipPeriod record
  * **Ensure that the signup from/to dates don't overlap with any other MembershipPeriod's**
* Create a new MembershipTypePeriod record for each MembershipType (Coach, Adult, etc.)
* Create a new 'BC Insurance' MembershipTypePeriodExtra record for each MembershipTypePeriod
* Create new discount extras (additional adult, low income, etc.) for each MembershipTypePeriod that can have discounts
* Check Stripe pay-out settings