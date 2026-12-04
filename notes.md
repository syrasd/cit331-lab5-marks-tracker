## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | ... | ... |

##
Writing `read` as a short method keeps its logic focused on a single responsibility, making the code easier to understand, test, and maintain.

## Objects and JSON (Task 2)
 
1. G2 and G3 look similar. Why did only G3 change the original object?
2. Why is F2 undefined, and how would you fix it?
3. When is ?? better than || ?
4. Which error name did JSON.parse produce for single-quoted text?
5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?

## Sorting
Without the copy [...records], sort() rearranges the real records array itself, so a change in the view (the sort order) also changed the data; sorting a copy keeps the original order safe.


## 
I type the lines from 5.3 test the validators and it is successfully tested.

##
I Test form behaviour from 5.5

## Validation 

##
Test backup tools done. 6.5

## Storage and security

## Storage and security

1. Why did the hostile record not appear?
The hostile record had a wrong course name, it was actually HTML code. When the page loaded, my loadRecords() function checked every saved record, and this one did not pass the course rule (course must be like CIT331). So the page simply removed it, and only the correct record was shown. That is why the bad record did not appear.

2. Which two defences protected me?
->Validating on load: before using the saved data, the page checks every record with isValidRecord. The wrong records are removed there only.
->textContent: even if some bad text comes inside, textContent shows it as normal text only. It does not run it as code, that is why the page title did not become HACKED.

3. Why is validating on the client alone never enough?
Because the client side is in the hands of the user. Anyone can open DevTools, change the localStorage, or stop the JavaScript, so he can easily skip my checks. Client side validation is only to help the normal users. The server must check the data again, because the user cannot change the server.


## Bug log (Task 7)
| # | Symptom (what I saw) | Cause | Fix |
| 1 | double(4) gave undefined, expected 8 | The arrow function had curly braces but no return, so it returned nothing | const double = (n) => n * 2; |
| 2 | sortNumbers gave [1,10,100,9] | sort() with no compare function sorts as text, so 100 comes before 9 | .sort((a, b) => a - b) |
| 3 | isPass(50) gave false, expected true | I used > so exactly 50 did not pass | Use >= 50 |
| 4 | total([1, 2, 3]) gave null (it was NaN) | The loop used <=, so it read one item after the end, which is undefined | Use i < numbers.length |
| 5 | average([]) crashed with an error about reduce of empty array | reduce had no starting value, so it fails on an empty array | Return 0 if the array is empty, and use reduce(..., 0) |
| 6 | removeId gave [{"id":1},{"id":1}] | I used = (assign) instead of !==, so every item was kept and changed | item.id !== id |
| 7 | cheapNames gave undefined | forEach returns undefined, it does not make a new array | Use map after filter |
| 8 | withMarks gave [9,9], the original also changed | const copy = record is not a copy, it is the same object | return { ...record, obtained: marks }; |
| 9 | parseOrEmpty("not json") crashed with an error | JSON.parse throws an error on bad text | Wrap in try/catch and return [] |
| 10 | isCourseCode("CIT3315") gave true, expected false | The regex had no ^ and $, so it matched part of the text | /^[A-Z]{3}\d{3}$/ |


##
W3c shows "Document checking completed. No errors or warnings to show."