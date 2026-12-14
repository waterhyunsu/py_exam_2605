# Python · 웹 데이터 읽기

Jupyter Notebook에서 HTTP 응답을 받고 HTML 요소와 JSON 데이터를 읽는 과정을 연습한 기록입니다.

| 노트북 | 학습 내용 |
| --- | --- |
| [scrap.ipynb](scrap.ipynb) | HTTP 요청과 HTML 요소 선택 |
| [teacher.ipynb](teacher.ipynb) | 수업 예제와 파싱 과정 복습 |
| [api.test.ipynb](api.test.ipynb) | API 응답과 JSON 구조 확인 |

## 로컬에서 열기

```bash
python -m pip install jupyterlab requests beautifulsoup4
python -m jupyter lab
```

외부 사이트의 응답과 HTML 구조는 바뀔 수 있습니다. 저장된 출력과 셀을 다시 실행한 결과를 비교해 보세요.
