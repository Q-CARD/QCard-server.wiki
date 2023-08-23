## 🧑‍💻Account API - **/account**
1. `POST` /account/signIn
2. `POST` /account/signUp
3. `GET` /account/profile
4. `GET` /account/{account_id}

## 🤔Question API
1. `GET` /question/{category}
2. `GET` /question/{question_id}

## 💡Answer API
1. `POST` /question/{question_id}/answer
2. `GET` /question/{question_id}/answer
3. `GET` /question/{question_id}/answer/me
4. `GET` /answer/me
5. `PATCH` /answer/{answer_id}

## 📷Interview API
1. `GET` /interview/new
2. `GET` /interview/{interview_id}
3. `POST` /interview/{interview_id}/{question_id}/answer
4. `GET` /interview/{account_id}