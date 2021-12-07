REGEXP_REPLACE(column, '<[^>]*>|\&([^;])*;', '')


SELECT REGEXP_REPLACE(

'<span style=""background-color: rgb(255, 255, 255);"">[MC2]</span><br style=""background-color: rgb(255, 255, 255);""><span style=""background-color: rgb(255, 255, 255);""><1.상담내용></span><br style=""background-color: rgb(255, 255, 255);"">기준이는 지금 수업중에 열심히 잘 따라오고 선생님이 하는 말들을 다 이해하고 수업시간에도 스스로 하겠다고 적극적으로 잘 참여를 합니다. 이제 기준이가 6학년 이기 때문에 에이스로 넘어가야하는 단계이기 때문에 
이번에 간담회에 오시면 좋으실 거라고 말씀드렸습니다. 어머님께서 혹시라도 어떤 것을 하면 좋으실지 여쭤보셔서 문법책 추천 드리고 지금 굉장히 
잘하고 있으니 걱정 안하셔도 되다고 말씀드림. 자세한 부분은 간담회때 오시면 설명 가능하다고 말씀드림. 
<br style=""background-color: rgb(255, 255, 255);""><p class=""p1"" style=""background-color: rgb(255, 255, 255);""><2. 애로사항 및 해결책><span class=""Apple-converted-space""></span></p><p class=""p1"" style=""background-color: rgb(255, 255, 255);"">없음<span class=""Apple-converted-space""></span></p><br style=""background-color: rgb(255, 255, 255);""><p class=""p1"" style=""background-color: rgb(255, 255, 255);""><3. 기타전달사항></p><br style=""background-color: rgb(255, 255, 255);""><p class=""p1"" style=""background-color: rgb(255, 255, 255);"">카니발 전달, 간담회 참석여부 확정</p>'

, '<[^>]>|&([^;]);', '') AS BB


, '<span style=""background-color: rgb(255, 255, 255);"">[MC2]</span><br style=""background-color: rgb(255, 255, 255);""><span style=""background-color: rgb(255, 255, 255);""><1.상담내용></span><br style=""background-color: rgb(255, 255, 255);"">기준이는 지금 수업중에 열심히 잘 따라오고 선생님이 하는 말들을 다 이해하고 수업시간에도 스스로 하겠다고 적극적으로 잘 참여를 합니다. 이제 기준이가 6학년 이기 때문에 에이스로 넘어가야하는 단계이기 때문에 
이번에 간담회에 오시면 좋으실 거라고 말씀드렸습니다. 어머님께서 혹시라도 어떤 것을 하면 좋으실지 여쭤보셔서 문법책 추천 드리고 지금 굉장히 
잘하고 있으니 걱정 안하셔도 되다고 말씀드림. 자세한 부분은 간담회때 오시면 설명 가능하다고 말씀드림. 
<br style=""background-color: rgb(255, 255, 255);""><p class=""p1"" style=""background-color: rgb(255, 255, 255);""><2. 애로사항 및 해결책><span class=""Apple-converted-space""></span></p><p class=""p1"" style=""background-color: rgb(255, 255, 255);"">없음<span class=""Apple-converted-space""></span></p><br style=""background-color: rgb(255, 255, 255);""><p class=""p1"" style=""background-color: rgb(255, 255, 255);""><3. 기타전달사항></p><br style=""background-color: rgb(255, 255, 255);""><p class=""p1"" style=""background-color: rgb(255, 255, 255);"">카니발 전달, 간담회 참석여부 확정</p>'
 AS AA
FROM DUAL



SELECT REGEXP_REPLACE(column, '<[^>]*>|\&([^;])*;', '')  FROM dual