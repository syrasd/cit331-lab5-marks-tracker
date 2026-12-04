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
