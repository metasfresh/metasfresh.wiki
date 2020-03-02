https://github.com/ryanmcdermott/clean-code-javascript as our coding guideline.

# More precisely, what does that mean?

## For Reviewer
It means that when the reviewer is reviewing the code he/she will make sure the code quality is accordingly to those rules. If the code is not up to those standards it is higly advisable to refuse the integration and ask the initial developer to do the required changes.

## For Developer:
It means that those coding standards are respected as much as possible while developing. Exceptions from coding guidelines shall be documented (on issue page or directly in the code... depends on the situation).

### While doing concepting & estimation:

Please keep in mind the resulting code shall have that quality.

Consider applying [The Boy Scout Rule](https://www.oreilly.com/library/view/97-things-every/9780596809515/ch08.html) as much as possible. So basically consider refactoring the code around.

This refactoring step shall be estimated explicitly in the concept.
This will help the product owner to decide if we want to invest in that refactoring or not.

Consider & estimate automatic testing.
* use cypress for e2e testing
* use any other framework for unit/component testing (see https://github.com/ryanmcdermott/clean-code-javascript#testing)
If automatic testing cannot be done, please explicitly write in the concept why.
