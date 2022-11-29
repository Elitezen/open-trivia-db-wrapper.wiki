# Documentation (2.0.0)

<hr>

## Functions

### getQuestions

> Fetches an array of questions that match the provided options.

getQuestions(options?:[Partial](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)<[QuestionOptions](#QuestionOptions)>): [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Question](#Question)[]>

```js
await getQuestions({
   amount: 50,
   category: 'History',
   difficulty: 'hard',
   type: 'multiple',
   encoding: 'none',
   session: aSessionInstance
})
```

### getCategory

> Fetches a trivia category's data. Duplicate of `Category.getCategory()`.

getCategory(arg: [CategoryResolvable](#CategoryResolvable)): [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[CategoryData](#CategoryData)>

```js
await getCategory(9)
```

<hr>

## Classes

### Category

*Properties*:
- ### *static* .allNames
   > An array of all category names. Use `Category.random()` for a random pick.

   type: **[CategoryNameType](#CategoryNameType)[]**

*Methods*:
- ### *static* .decodeEncodedCategoryName(str: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)): [CategoryNameType](#CategoryNameType) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)
   > Decodes a URLLegacy, URL3968 or Base64 category name.
   ```js
   Category.decodeEncodedCategoryName('TXl0aG9sb2d5') // 'Mythology'
   ```
- ### *static* .[getCategory](#getCategory)()
   > Taken from the function with the same name.
- ### *static* .idByName(name: [CategoryNameType](#CategoryNameType)): [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)
   > Returns a category id when given it's name.
   ```js
   Category.idByName('General Knowledge') // 9
   ```
- ### *static* .nameById(id: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number): [CategoryNameType](#CategoryNameType)) | [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)
   > Returns a category name when given it's id.
   ```js
   Category.nameById(9) // 'General Knowledge'
   ```
- ### *static* .random(resolvableType?: ["name"] | "id"): [CategoryNameType](#CategoryNameType) | [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
   > Picks a random category name or id.

### Session
*Properties*:
- ### token
   > This session's current token

   type: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

*Methods*:
- ### .assert(): [void](https://www.typescriptlang.org/docs/handbook/basic-types.html#void)
   > Checks if the session has been initialized or holds a token. Emits a warning if not. (Intended for internal use)
- ### .start(): [void](https://www.typescriptlang.org/docs/handbook/basic-types.html#void)
   > Generates a session token and assigns it to the instance [Session.token](#token).
- ### .reset(): [void](https://www.typescriptlang.org/docs/handbook/basic-types.html#void)
   > Resets the current session's data.

<hr>

## Typings

**Enums**

### CategoryNames
```ts
enum CategoryNames {
  "General Knowledge" = 9,
  "Entertainment: Books",
  "Entertainment: Film",
  "Entertainment: Music",
  "Entertainment: Musicals & Theatres",
  "Entertainment: Television",
  "Entertainment: Video Games",
  "Entertainment: Board Games",
  "Science & Nature",
  "Science: Computers",
  "Science Mathematics",
  "Mythology",
  "Sports",
  "Geography",
  "History",
  "Politics",
  "Art",
  "Celebrities",
  "Animals",
  "Vehicles",
  "Entertainment: Comics",
  "Science: Gadgets",
  "Entertainment: Japanese Anime & Manga",
  "Entertainment: Cartoon & Animations",
}
```

### QuestionDifficulties
```ts
enum QuestionDifficulties {
  Easy = "easy",
  Medium = "medium",
  Hard = "hard",
}
```

### QuestionEncodings
```ts
enum QuestionEncodings {
  Base64 = "base64",
  None = "none",
  Url3986 = "url3986",
  UrlLegacy = "urlLegacy",
}
```

### QuestionTypes
```ts
enum QuestionTypes {
  Multiple = "multiple",
  Boolean = "boolean",
}
```

<hr>

**Interfaces**

### Category Data

> A category's API Data

Types Included: **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), [CategoryNameType](#CategoryNameType)**

```ts
interface CategoryData {
  id: number;
  name: CategoryNameType;
  questionCount: {
    total: number;
    easy: number;
    medium: number;
    hard: number;
  };
}
```

### MinifiedCategoryData

> Category data that comes inside a [Question](#Question)

Types Included: **[CategoryData](#CategoryData)**

```ts
interface MinifiedCategoryData {
  id: number;
  name: string;
  getData: () => Promise<CategoryData>; // Fetch full category data
}
```

### Question

> A fetched trivia question

Types Included: **[MinifiedCategoryData](#MinifiedCategoryData), [QuestionTypeType](#QuestionTypeType), [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

```ts
interface Question {
  category: MinifiedCategoryData; // A portion of the category's API data
  type: QuestionTypeType;
  difficulty: QuestionDifficultyType;
  value: string; // The question itself
  correctAnswer: string;
  incorrectAnswers: string[];
  allAnswers: string[]; // The correct and incorrect answers in one array, shuffled
  checkAnswer: (str: string, caseSensitive?: boolean) => boolean; // Returns true if the given string matches .correctAnswer
}
```

### QuestionOptions

> Data describing target questions

Types Included: **[CategoryResolvable](#CategoryResolvable), [QuestionDifficultyType](#QuestionDifficultyType), [QuestionDifficulties](#QuestionDifficulties), [QuestionTypeType](#QuestionTypeType), [QuestionTypes](#QuestionTypes), [QuestionEncodingType](#QuestionEncodingType), [QuestionEncodings](#QuestionEncodings), [Session](#Session), [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)**

```ts
interface QuestionOptions ... {
  amount: number;
  category: CategoryResolvable;
  difficulty: QuestionDifficultyType | QuestionDifficulties;
  type: QuestionTypeType | QuestionTypes;
  encode: QuestionEncodingType | QuestionEncodings;
  session: Session | string | null;
}
```

<hr>

**Types**

### CategoryNameType

> All string category names

Types Included: **[CategoryNames](#CategoryNames)**

```ts
type CategoryNameType = keyof typeof CategoryNames;
```

### CategoryResolvable

> A value that can be resolved into an OpenTDB category

Types Included: **[CategoryNameType](#CategoryNameType), [CategoryNames](#CategoryNames), [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

```ts
type CategoryResolvable = CategoryNameType | CategoryNames | number;
```

### QuestionDifficultyType

> A string difficulty

```ts
type QuestionDifficultyType = "easy" | "medium" | "hard"
```

### QuestionEncodingType

> A string encoding format

```ts
type QuestionEncodingType = "none" | "base64" | "url3986" | "urlLegacy";
```

### QuestionTypeType

> A string question type (multiple choice/true or false)

```ts
type QuestionTypeType = "multiple" | "boolean";
```