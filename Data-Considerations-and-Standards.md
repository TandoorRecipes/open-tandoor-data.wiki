# Tandoor Open Data Conventions

These conventions are discussed on discord and in this pad https://etherpad.wikimedia.org/p/V9gGjw-CAk8oigAODMzc

## FDC import 

When importing nutrional details from https://fdc.nal.usda.gov/, prefer raw ingredients over prepared ones.

## Slugs

Use slugs that are as specific as possible without unnecessary fillers:
- use **food-sausage-chorizo** instead of **food-sausage-pork-chorizo-link-or-ground-cooked-pan-fried**
- use **food-asparagus-green** instead of **food-asparagus**

## Names

Use names that people would typically put on their grocery list.
- **Sugar** instead of **Sugar granulated**
- **Olive Oil** instead of **Olive Oil extra-virgin**

Avoid categories in names
- **Chorizo** instead of **Chorizo Sausage**
- **Parmesan** instead of **Parmesan Cheese**

### Capitalization

Capitalize ingredients:
- **Basil**
- **Pistachio Kernels**

Lowercase distinctions:
- **Basil dried**
- **Pistachio Kernels roasted**

### Syntax

Write multi-word ingedrient names from general to specific:
- **Vinegar Cider** instead of **Cider Vinegar**
- **Beans Kidney** instead of **Kidney Beans**
@vabene: i am not sure if this rule actually applies to everything. I germany i would say Kindey Beans, for the cider example i am unsure. Not sure if there is general rule but i think the rule from "Names" already summarizes it well (use what people would put in recipes/grocery lists)

Do not use punctuation in names (no ",.:/()" etc...)

### Adjectives

Avoid adjectives for the natural/unprocessed state of food (unprocessed is the default in cooking)
- use **Basil** instead of **Basil fresh**
- use **Peanuts** instead of **Peanuts raw**

Use adjectives for processed food
- **Basil dried**
- **Peanuts oil-roasted**
@vabene: do you write it this way in a recipe in america? in germany i would write dried Basil 

Avoid adjectives that describe a default variety
- use **Asparagus** instead of **Asparagus green**  @vabene maybe we find a better example here because asparagus defaults to white in germany, green would be specifically written ... (interesting cultural difference)
- use **Butter** instead of **Butter unsalted** (note: the slug should still be specific: **food-butter-unsalted**)

Use adjectives that describe a diversion from the default
- **Asparagus white**
- **Butter salted**

## Plurals

Do not use singular forms for ingredients that never get counted:
- **Sesame Seeds**
- **Grapes**
In this case, enter the plural from into the singular field as well. This should be the case for anything that always gets measured by weight or volume instead of pieces.

## Variations

Some foods have different variations depending on their culture. Milk for example can come with 0%, 1.5%, 2%, 3%, ...

For very important foods like milk try to consult with the community to find out cultural differences, in this example we agreed on adding the foods "Milk 0%", "Milk 1-2%" and "Milk 2-4%" as it seems to encompass most needs and people can easily modify it for their needs after importing. 

For Foods like flour try to be specific about the versions as "All Purpose Flour" in the US would be a 550 in europe while the all purpose flour there is 405. 

For less important foods try adding the variants you find most useful but be specific about which one you mean so translaters and users alike dont get confused.