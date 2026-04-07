TASK 1:
S.No	Field	Type	Action	Justification
1	full_name	Direct PII	Drop	Direct IDentification
2	email	Direct PII	Drop	Direct IDentification
3	date_of_birth	Indirect PII	Mask 	DOB+age 
4	zip_code	Indirect PII	Mask 	Full zip is dangerousm use 2-3 digits or broader region
5	job_title	Indirect PII	pseudonymize	Rare Job titiles can identify individiuals
6	diagnosis_notes	Direcet PHI	pseudonymize	Free text can leak names

<img width="666" height="141" alt="image" src="https://github.com/user-attachments/assets/1135ac82-8c2c-4a3c-84e3-69913cc0d09e" />
TASK 2:

Violation 1: Hardcoded API Key
API_KEY = "free_tier_key_abc123"

Violation 2: Bulk scraping without rate limiting / consent
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
