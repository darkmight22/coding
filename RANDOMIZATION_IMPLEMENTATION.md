# Quiz Randomization Implementation

## Overview
This document describes the randomization system implemented for the CodeMCQ Arena quiz platform. The system ensures that:
- Questions are shuffled in random order on every quiz attempt
- Options within each question are randomized
- Original data remains unchanged (deep copies are used)
- Each quiz attempt receives a unique randomization

## Architecture

### Backend (Python/Flask)

#### 1. **data_loader.py** - Randomization Functions

**New Functions Added:**

- `shuffle_options(question: Dict) -> Dict`
  - Takes a question and returns a deep copy with shuffled options
  - Preserves correct answer mapping
  - Does NOT modify original question

- `shuffle_quiz_questions(quiz: Dict) -> Dict`
  - Takes a quiz and returns a deep copy with:
    - Shuffled question order
    - Shuffled options within each question
  - Does NOT modify original quiz data

- `get_randomized_quiz(language: str, level: str) -> Optional[Dict]`
  - Loads a quiz and returns randomized version
  - Each call produces a new random order

- `get_randomized_quiz_by_id(quiz_id: str) -> Optional[Dict]`
  - Alternative function using quiz_id format (language_level)

**Algorithm:**
- Uses Python's `random.shuffle()` for Fisher-Yates shuffle
- Uses `copy.deepcopy()` to ensure original data integrity

### Backend (Flask Routes)

#### 2. **quiz_start Route** - Question Order Setup
```python
@app.route('/quiz/start/<language>/<level>')
```
- Loads quiz with `get_randomized_quiz()`
- Stores randomized questions in Flask session:
  - Key: `quiz_attempt_questions_{quiz_id}`
  - Value: List of randomized questions
- Creates attempt record in database
- Ensures consistent question order throughout the attempt

#### 3. **quiz_question Route** - Question Display
```python
@app.route('/quiz/question/<int:attempt_id>/<int:q_no>', methods=['GET', 'POST'])
```
- Retrieves randomized questions from session
- Fallback: Reloads and randomizes if session expires
- Processes answer submissions
- Calculates correctness based on shuffled option IDs
- Options remain shuffled in same order for consistency

#### 4. **quiz_submit Route** - Results Calculation
```python
@app.route('/quiz/submit/<int:attempt_id>')
```
- Uses randomized questions from session
- Calculates score based on shuffled question order
- Cleans up session data after completion
- Prevents session leakage between attempts

#### 5. **result Route** - Results Display
```python
@app.route('/result/<int:attempt_id>')
```
- Retrieves randomized questions from session
- Displays results with shuffled question order
- Fallback to original questions if session expired

### Frontend (JavaScript)

#### **main.js** - Shuffle Utilities

**New Functions Added:**

- `fisherYatesShuffle(array: Array) -> Array`
  - Implements Fisher-Yates shuffle algorithm
  - Modifies array in-place efficiently
  - Time complexity: O(n)
  - Space complexity: O(1)

- `getShuffledCopy(array: Array) -> Array`
  - Creates shallow copy of array
  - Shuffles the copy using Fisher-Yates
  - Does NOT modify original array
  - Safe for immutable requirements

## Data Flow

### Quiz Attempt Lifecycle

```
1. User clicks "Start Quiz"
   ↓
2. quiz_start() route executed
   - get_randomized_quiz() called
   - Questions shuffled (order + options)
   - Randomized questions stored in session['quiz_attempt_questions_{quiz_id}']
   - Attempt record created in database
   ↓
3. User answers questions (quiz_question routes)
   - Questions displayed in randomized order
   - Options shown in randomized order
   - Answers submitted and stored with question IDs
   ↓
4. User submits quiz (quiz_submit route)
   - Score calculated using randomized question order
   - Randomized questions from session used
   - Session cleaned up
   ↓
5. Results displayed (result route)
   - Questions shown in same randomized order as attempt
   - User sees results for randomized sequence
```

## Key Features

### 1. **Data Integrity**
- Original quiz data in JSON files never modified
- Deep copies created for randomization
- No side effects on subsequent quiz loads

### 2. **Consistency Within Attempt**
- Questions maintain same random order throughout attempt
- Options maintain same random order throughout attempt
- Prevents confusion from changing question order mid-attempt

### 3. **Uniqueness Between Attempts**
- Each new quiz attempt gets fresh randomization
- Different order from previous attempt (with high probability)
- Users cannot memorize question sequences

### 4. **Session Management**
- Randomized questions stored in Flask session
- Session key: `quiz_attempt_questions_{quiz_id}`
- Fallback: Reload if session expires
- Cleaned up after quiz completion

### 5. **Performance**
- Randomization happens at quiz start (not per question)
- No repeated shuffling during attempt
- Minimal performance impact
- Fisher-Yates algorithm: O(n) time, O(n) space

## Testing Results

```
✓ Questions randomized between attempts
✓ Options randomized within questions
✓ Question order differs per attempt
✓ Option order differs from original
✓ Original quiz data unchanged
✓ All questions present (no loss)
✓ No duplicate questions
✓ Correct answer mapping preserved
```

## Implementation Details

### Question Randomization
```python
# Before
[Q1, Q2, Q3, Q4, Q5]

# After Shuffle 1
[Q3, Q1, Q5, Q2, Q4]

# After Shuffle 2
[Q2, Q4, Q1, Q3, Q5]
```

### Option Randomization
```python
# Before
Q1: [A: "Wrong", B: "Correct", C: "Wrong", D: "Wrong"]

# After Shuffle
Q1: [C: "Wrong", B: "Correct", A: "Wrong", D: "Wrong"]
     (Options shuffled but is_correct flag remains with correct answer)
```

## Usage Examples

### Backend - Get Randomized Quiz
```python
from data_loader import get_randomized_quiz

# Get randomized quiz
quiz = get_randomized_quiz('python', 'easy')

# Each call produces different order
quiz1 = get_randomized_quiz('python', 'easy')
quiz2 = get_randomized_quiz('python', 'easy')
# quiz1['questions'][0]['id'] likely != quiz2['questions'][0]['id']
```

### Frontend - JavaScript Shuffle
```javascript
// Shuffle and return new array (original unchanged)
const shuffled = getShuffledCopy([1, 2, 3, 4, 5]);

// Direct shuffle (modifies array)
const arr = [1, 2, 3, 4, 5];
fisherYatesShuffle(arr);
// arr is now shuffled
```

## Backwards Compatibility

- All original functions (`load_quiz`, `get_quiz_by_id`, etc.) preserved
- No breaking changes to existing routes
- New randomized functions are additions only
- Fallback mechanisms handle session loss gracefully

## Future Enhancements

1. **Question Limiting**: Support selecting N random questions from larger pools
2. **Database Caching**: Store question sequences for audit trails
3. **Seeded Randomization**: Optional deterministic shuffle for testing
4. **Distribution Tracking**: Analytics on which questions appear first
5. **Difficulty Weighting**: Randomize while maintaining difficulty distribution

## Maintenance Notes

- Keep `copy.deepcopy()` for nested structures
- Don't remove fallback randomization in quiz_question route
- Monitor session size if quizzes grow large
- Test thoroughly when adding/removing questions from JSON files

---

**Implementation Date:** February 2026
**Status:** ✅ Production Ready
