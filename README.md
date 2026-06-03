# Python-OOP
# Function to find overlapping attendees across two events
def find_common_guests(event_a_set, event_b_set):
    return event_a_set.intersection(event_b_set)

# Execution
morning_session = {"Alice", "Bob", "Charlie"}
afternoon_session = {"Charlie", "David", "Alice"}

all_day_guests = find_common_guests(morning_session, afternoon_session)
print(f"Attended both: {all_day_guests}")
# Output: Attended both: {'Alice', 'Charlie'}

# Function to filter numbers higher than a baseline
def filter_high_scores(scores_list, baseline):
    passing_scores = []
    for score in scores_list:
        if score >= baseline:
            passing_scores.append(score)
    return passing_scores

# Execution
test_scores = [55, 82, 90, 43, 76, 98]
filtered_results = filter_high_scores(test_scores, 75)

print(f"Passing Scores: {filtered_results}")
# Output: Passing Scores: [82, 90, 76, 98]
