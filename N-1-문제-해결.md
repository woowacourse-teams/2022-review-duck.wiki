# N+1 문제 해결

## 쿼리 확인

각각 조회는 [[DB 인덱스 관련 ](https://www.notion.so/DB-b7c42f6883d44a9a9f0dfd7028c0f3ec)](https://www.notion.so/DB-b7c42f6883d44a9a9f0dfd7028c0f3ec) 에 나온 내용 확인 

### Review

- 단일 리뷰 조회
    - Review의 List<QuestionAnswer> 에서 각 Question과 Answer를 N번 조회
    - Question과 Answer의 전략을 EAGER로 변경함으로써 해결
    - 결과
        - id로 review 조회
            
            Hibernate:
            select
            review0_.id as id1_3_0_,
            review0_.created_at as created_2_3_0_,
            review0_.updated_at as updated_3_3_0_,
            review0_.is_private as is_priva4_3_0_,
            review0_.likes as likes5_3_0_,
            review0_.member_id as member_i7_3_0_,
            review0_.review_form_id as review_f8_3_0_,
            review0_.title as title6_3_0_
            from
            review review0_
            where
            review0_.id=?
            
        - 즉시로딩으로 QuestionAnswer, Question, Answer 조회
            
            Hibernate:
            select
            questionan0_.review_id as review_i5_2_0_,
            questionan0_.id as id1_2_0_,
            questionan0_.id as id1_2_1_,
            questionan0_.answer_id as answer_i3_2_1_,
            questionan0_.position as position2_2_1_,
            questionan0_.review_form_question_id as review_f4_2_1_,
            answer1_.id as id1_0_2_,
            answer1_.answer_value as answer_v2_0_2_,
            reviewform2_.id as id1_5_3_,
            reviewform2_.description as descript2_5_3_,
            reviewform2_.position as position3_5_3_,
            reviewform2_.question_value as question4_5_3_
            from
            question_answer questionan0_
            left outer join
            answer answer1_
            on questionan0_.answer_id=answer1_.id
            left outer join
            review_form_question reviewform2_
            on questionan0_.review_form_question_id=reviewform2_.id
            where
            questionan0_.review_id=?
            order by
            questionan0_.position asc
            
        - id로 reviewForm 조회
            
            Hibernate:
            select
            reviewform0_.id as id1_4_0_,
            reviewform0_.created_at as created_2_4_0_,
            reviewform0_.updated_at as updated_3_4_0_,
            reviewform0_.code as code4_4_0_,
            reviewform0_.is_active as is_activ5_4_0_,
            reviewform0_.member_id as member_i7_4_0_,
            reviewform0_.title as title6_4_0_
            from
            review_form reviewform0_
            where
            reviewform0_.id=?
            
        - ReviewForm의 Question 조회 → 최신화된 회고폼의 질문들 필요하기 때문
            
            Hibernate:
            select
            reviewform0_.review_form_id as review_f5_5_0_,
            reviewform0_.id as id1_5_0_,
            reviewform0_.id as id1_5_1_,
            reviewform0_.description as descript2_5_1_,
            reviewform0_.position as position3_5_1_,
            reviewform0_.question_value as question4_5_1_
            from
            review_form_question reviewform0_
            where
            reviewform0_.review_form_id=?
            order by
            reviewform0_.position asc
            
- 타임라인조회
    
    review 한개당 QuestionAnswer가 하나씩 배정되는데 이 QuestionAnswer가 n번 불리는듯. ⇒ batchsize로 변환!
    
    - is_private이 false인 review 조회
        
        Hibernate:
        select
        review0_.id as id1_3_,
        review0_.created_at as created_2_3_,
        review0_.updated_at as updated_3_3_,
        review0_.is_private as is_priva4_3_,
        review0_.likes as likes5_3_,
        review0_.member_id as member_i7_3_,
        review0_.review_form_id as review_f8_3_,
        review0_.title as title6_3_
        from
        review review0_
        where
        review0_.is_private=false
        order by
        review0_.likes desc limit ?
        
    - Member 조회
        
        Hibernate:
        select
        member0_.id as id1_1_0_,
        member0_.created_at as created_2_1_0_,
        member0_.updated_at as updated_3_1_0_,
        member0_.is_admin as is_admin4_1_0_,
        member0_.nickname as nickname5_1_0_,
        member0_.profile_url as profile_6_1_0_,
        member0_.social_id as social_i7_1_0_,
        member0_.social_nickname as social_n8_1_0_
        from
        member member0_
        where
        member0_.id=?
        
    - reviewForm 조회
        
        Hibernate:
        select
        reviewform0_.id as id1_4_0_,
        reviewform0_.created_at as created_2_4_0_,
        reviewform0_.updated_at as updated_3_4_0_,
        reviewform0_.code as code4_4_0_,
        reviewform0_.is_active as is_activ5_4_0_,
        reviewform0_.member_id as member_i7_4_0_,
        reviewform0_.title as title6_4_0_
        from
        review_form reviewform0_
        where
        reviewform0_.id=?
        
    - (수정 전)즉시로딩으로 QuestionAnswer, Question, Answer 조회 ⇒ 리뷰 개수만큼
        
        Hibernate:
        select
        questionan0_.review_id as review_i5_2_0_,
        questionan0_.id as id1_2_0_,
        questionan0_.id as id1_2_1_,
        questionan0_.answer_id as answer_i3_2_1_,
        questionan0_.position as position2_2_1_,
        questionan0_.review_form_question_id as review_f4_2_1_,
        answer1_.id as id1_0_2_,
        answer1_.answer_value as answer_v2_0_2_,
        reviewform2_.id as id1_5_3_,
        reviewform2_.description as descript2_5_3_,
        reviewform2_.position as position3_5_3_,
        reviewform2_.question_value as question4_5_3_
        from
        question_answer questionan0_
        left outer join
        answer answer1_
        on questionan0_.answer_id=answer1_.id
        left outer join
        review_form_question reviewform2_
        on questionan0_.review_form_question_id=reviewform2_.id
        where
        questionan0_.review_id=?
        order by
        questionan0_.position asc
        
    - (수정 후) batch size로 가져올 수 있도록 수정
        
        Hibernate:
        select
        questionan0_.review_id as review_i4_2_3_,
        questionan0_.id as id1_2_3_,
        questionan0_.id as id1_2_2_,
        questionan0_.answer_id as answer_i3_2_2_,
        questionan0_.position as position2_2_2_,
        questionan0_.review_id as review_i4_2_2_,
        questionan0_.review_form_question_id as review_f5_2_2_,
        answer1_.id as id1_0_0_,
        answer1_.answer_value as answer_v2_0_0_,
        reviewform2_.id as id1_5_1_,
        reviewform2_.description as descript2_5_1_,
        reviewform2_.position as position3_5_1_,
        reviewform2_.question_value as question4_5_1_
        from
        question_answer questionan0_
        left outer join
        answer answer1_
        on questionan0_.answer_id=answer1_.id
        left outer join
        review_form_question reviewform2_
        on questionan0_.review_form_question_id=reviewform2_.id
        where
        questionan0_.review_id in (
        ?, ?, ?
        )
        
- 개인이 쓴 회고 조회
    - socialId로 member 조회
        
        Hibernate:
        select
        member0_.id as id1_1_,
        member0_.created_at as created_2_1_,
        member0_.updated_at as updated_3_1_,
        member0_.is_admin as is_admin4_1_,
        member0_.nickname as nickname5_1_,
        member0_.profile_url as profile_6_1_,
        member0_.social_id as social_i7_1_,
        member0_.social_nickname as social_n8_1_
        from
        member member0_
        where
        member0_.social_id=?
        
    - memberId로 review 조회
        
        Hibernate:
        select
        review0_.id as id1_3_,
        review0_.created_at as created_2_3_,
        review0_.updated_at as updated_3_3_,
        review0_.is_private as is_priva4_3_,
        review0_.likes as likes5_3_,
        review0_.member_id as member_i7_3_,
        review0_.review_form_id as review_f8_3_,
        review0_.title as title6_3_
        from
        review review0_
        where
        review0_.member_id=?
        and review0_.is_private=false
        order by
        review0_.updated_at desc limit ?
        
    - 즉시로딩 + reviewId로 QuestionAnswer, Question, Answer 조회 ⇒ 얘도 리뷰개수만큼
        
        Hibernate:
        select
        questionan0_.review_id as review_i5_2_0_,
        questionan0_.id as id1_2_0_,
        questionan0_.id as id1_2_1_,
        questionan0_.answer_id as answer_i3_2_1_,
        questionan0_.position as position2_2_1_,
        questionan0_.review_form_question_id as review_f4_2_1_,
        answer1_.id as id1_0_2_,
        answer1_.answer_value as answer_v2_0_2_,
        reviewform2_.id as id1_5_3_,
        reviewform2_.description as descript2_5_3_,
        reviewform2_.position as position3_5_3_,
        reviewform2_.question_value as question4_5_3_
        from
        question_answer questionan0_
        left outer join
        answer answer1_
        on questionan0_.answer_id=answer1_.id
        left outer join
        review_form_question reviewform2_
        on questionan0_.review_form_question_id=reviewform2_.id
        where
        questionan0_.review_id=?
        order by
        questionan0_.position asc
        
    - reviewForm 조회
        
        Hibernate:
        select
        reviewform0_.id as id1_4_0_,
        reviewform0_.created_at as created_2_4_0_,
        reviewform0_.updated_at as updated_3_4_0_,
        reviewform0_.code as code4_4_0_,
        reviewform0_.is_active as is_activ5_4_0_,
        reviewform0_.member_id as member_i7_4_0_,
        reviewform0_.title as title6_4_0_
        from
        review_form reviewform0_
        where
        reviewform0_.id=?
        
- 리뷰 생성
    - 수정 전
        - code로 리뷰폼 조회
            
            Hibernate:
            select
            reviewform0_.id as id1_4_,
            reviewform0_.created_at as created_2_4_,
            reviewform0_.updated_at as updated_3_4_,
            reviewform0_.code as code4_4_,
            reviewform0_.is_active as is_activ5_4_,
            reviewform0_.member_id as member_i7_4_,
            reviewform0_.title as title6_4_
            from
            review_form reviewform0_
            where
            reviewform0_.code=?
            and reviewform0_.is_active=true
            
        - reviewFormQuestion N번 조회
            
            Hibernate:
            select
            reviewform0_.id as id1_5_0_,
            reviewform0_.description as descript2_5_0_,
            reviewform0_.position as position3_5_0_,
            reviewform0_.question_value as question4_5_0_
            from
            review_form_question reviewform0_
            where
            reviewform0_.id=?
            
        - review 생성
            
            Hibernate:
            insert
            into
            review
            (id, created_at, updated_at, is_private, likes, member_id, review_form_id, title)
            values
            (default, ?, ?, ?, ?, ?, ?, ?)
            
        - answer 생성 → 질문 개수만큼 반복
            
            Hibernate:
            insert
            into
            answer
            (id, answer_value)
            values
            (default, ?)
            
        - QuestionAnswer생성 → 질문 개수만큼 반복
            
            Hibernate:
            insert
            into
            question_answer
            (id, answer_id, position, review_form_question_id)
            values
            (default, ?, ?, ?)
            
        - QuestionAnser에 reviewId 넣음 (문제!)
            
            Hibernate:
            update
            question_answer
            set
            review_id=?
            where
            id=?
            
    - 수정 후
        - code로 리뷰 폼 조회
        
        Hibernate:
        select
        reviewform0_.id as id1_4_,
        reviewform0_.created_at as created_2_4_,
        reviewform0_.updated_at as updated_3_4_,
        reviewform0_.code as code4_4_,
        reviewform0_.is_active as is_activ5_4_,
        reviewform0_.member_id as member_i7_4_,
        reviewform0_.title as title6_4_
        from
        review_form reviewform0_
        where
        reviewform0_.code=?
        and reviewform0_.is_active=true
        Hibernate:
        select
        reviewform0_.id as id1_5_0_,
        reviewform0_.description as descript2_5_0_,
        reviewform0_.position as position3_5_0_,
        reviewform0_.question_value as question4_5_0_
        from
        review_form_question reviewform0_
        where
        reviewform0_.id=?
        Hibernate:
        select
        reviewform0_.id as id1_5_0_,
        reviewform0_.description as descript2_5_0_,
        reviewform0_.position as position3_5_0_,
        reviewform0_.question_value as question4_5_0_
        from
        review_form_question reviewform0_
        where
        reviewform0_.id=?
        Hibernate:
        select
        reviewform0_.id as id1_5_0_,
        reviewform0_.description as descript2_5_0_,
        reviewform0_.position as position3_5_0_,
        reviewform0_.question_value as question4_5_0_
        from
        review_form_question reviewform0_
        where
        reviewform0_.id=?
        Hibernate:
        insert
        into
        review
        (id, created_at, updated_at, is_private, likes, member_id, review_form_id, title)
        values
        (default, ?, ?, ?, ?, ?, ?, ?)
        Hibernate:
        insert
        into
        answer
        (id, answer_value)
        values
        (default, ?)
        Hibernate:
        insert
        into
        question_answer
        (id, answer_id, position, review_id, review_form_question_id)
        values
        (default, ?, ?, ?, ?)
        Hibernate:
        insert
        into
        answer
        (id, answer_value)
        values
        (default, ?)
        Hibernate:
        insert
        into
        question_answer
        (id, answer_id, position, review_id, review_form_question_id)
        values
        (default, ?, ?, ?, ?)
        Hibernate:
        insert
        into
        answer
        (id, answer_value)
        values
        (default, ?)
        Hibernate:
        insert
        into
        question_answer
        (id, answer_id, position, review_id, review_form_question_id)
        values
        (default, ?, ?, ?, ?)
        
    - 수정 이후  ⇒ questionAnswer에 reviewID 넣는 부분이 사라짐. (생성시에 한번에 넣음)
        
        Hibernate:
        insert
        into
        question_answer
        (id, answer_id, position, review_id, review_form_question_id)
        values
        (default, ?, ?, ?, ?)
        
- 리뷰 수정
    - 수정 전
        - id로 review 찾기
            
            Hibernate:
            select
            review0_.id as id1_3_0_,
            review0_.created_at as created_2_3_0_,
            review0_.updated_at as updated_3_3_0_,
            review0_.is_private as is_priva4_3_0_,
            review0_.likes as likes5_3_0_,
            review0_.member_id as member_i7_3_0_,
            review0_.review_form_id as review_f8_3_0_,
            review0_.title as title6_3_0_
            from
            review review0_
            where
            review0_.id=?
            
        - id로 reviewForm 찾기
            
            Hibernate:
            select
            reviewform0_.id as id1_5_0_,
            reviewform0_.description as descript2_5_0_,
            reviewform0_.position as position3_5_0_,
            reviewform0_.question_value as question4_5_0_
            from
            review_form_question reviewform0_
            where
            reviewform0_.id=?
            
        - id로 answer 찾기 & update
            
            Hibernate:
            select
            answer0_.id as id1_0_0_,
            answer0_.answer_value as answer_v2_0_0_
            from
            answer answer0_
            where
            answer0_.id=?
            
            Hibernate:
            update
            answer
            set
            answer_value=?
            where
            id=?
            
        - answer id로 QuestionAnswer 찾기 → answer 개수만큼 반복
            
            Hibernate:
            select
            questionan0_.id as id1_2_,
            questionan0_.answer_id as answer_i3_2_,
            questionan0_.position as position2_2_,
            questionan0_.review_form_question_id as review_f4_2_
            from
            question_answer questionan0_
            left outer join
            answer answer1_
            on questionan0_.answer_id=answer1_.id
            where
            answer1_.id=?
            
        - review 수정
            
            Hibernate:
            update
            review
            set
            updated_at=?,
            is_private=?,
            likes=?,
            member_id=?,
            review_form_id=?,
            title=?
            where
            id=?
            
        - QuestionAnswer review id null 설정
            
            Hibernate:
            update
            question_answer
            set
            review_id=null
            where
            review_id=?
            
        - QuestionAnswer review id update → answer 개수만큼 반복
            
            Hibernate:
            update
            question_answer
            set
            review_id=?
            where
            id=?
            
    - 수정 후
        - id로 review 찾기
            
            Hibernate:
            select
            review0_.id as id1_3_0_,
            review0_.created_at as created_2_3_0_,
            review0_.updated_at as updated_3_3_0_,
            review0_.is_private as is_priva4_3_0_,
            review0_.likes as likes5_3_0_,
            review0_.member_id as member_i7_3_0_,
            review0_.review_form_id as review_f8_3_0_,
            review0_.title as title6_3_0_
            from
            review review0_
            where
            review0_.id=?
            
        - id로 reviewForQuestion 찾기 ⇒ question 개수만큼
            
            Hibernate:
            select
            reviewform0_.id as id1_5_0_,
            reviewform0_.description as descript2_5_0_,
            reviewform0_.position as position3_5_0_,
            reviewform0_.question_value as question4_5_0_
            from
            review_form_question reviewform0_
            where
            reviewform0_.id=?
            
        - reviewId로 QuestionAnswer찾기
            
            Hibernate:
            select
            questionan0_.review_id as review_i4_2_3_,
            questionan0_.id as id1_2_3_,
            questionan0_.id as id1_2_2_,
            questionan0_.answer_id as answer_i3_2_2_,
            questionan0_.position as position2_2_2_,
            questionan0_.review_id as review_i4_2_2_,
            questionan0_.review_form_question_id as review_f5_2_2_,
            answer1_.id as id1_0_0_,
            answer1_.answer_value as answer_v2_0_0_,
            reviewform2_.id as id1_5_1_,
            reviewform2_.description as descript2_5_1_,
            reviewform2_.position as position3_5_1_,
            reviewform2_.question_value as question4_5_1_
            from
            question_answer questionan0_
            left outer join
            answer answer1_
            on questionan0_.answer_id=answer1_.id
            left outer join
            review_form_question reviewform2_
            on questionan0_.review_form_question_id=reviewform2_.id
            where
            questionan0_.review_id=?
            order by
            questionan0_.position asc
            
        - review를 update
            
            Hibernate:
            update
            review
            set
            updated_at=?,
            is_private=?,
            likes=?,
            member_id=?,
            review_form_id=?,
            title=?
            where
            id=?
            
        - answer 값 update → 값이 변경된 개수만큼 (새로 만들면 create)
            
            Hibernate:
            update
            answer
            set
            answer_value=?
            where
            id=?
            
    
- 리뷰 삭제
    - id로 review 찾기
        
        Hibernate:
        select
        review0_.id as id1_3_0_,
        review0_.created_at as created_2_3_0_,
        review0_.updated_at as updated_3_3_0_,
        review0_.is_private as is_priva4_3_0_,
        review0_.likes as likes5_3_0_,
        review0_.member_id as member_i7_3_0_,
        review0_.review_form_id as review_f8_3_0_,
        review0_.title as title6_3_0_
        from
        review review0_
        where
        review0_.id=?
        
    - 즉시로딩으로 review의 QuestionAnswer, Question, Answer 조회
        
        Hibernate:
        select
        questionan0_.review_id as review_i5_2_0_,
        questionan0_.id as id1_2_0_,
        questionan0_.id as id1_2_1_,
        questionan0_.answer_id as answer_i3_2_1_,
        questionan0_.position as position2_2_1_,
        questionan0_.review_form_question_id as review_f4_2_1_,
        answer1_.id as id1_0_2_,
        answer1_.answer_value as answer_v2_0_2_,
        reviewform2_.id as id1_5_3_,
        reviewform2_.description as descript2_5_3_,
        reviewform2_.position as position3_5_3_,
        reviewform2_.question_value as question4_5_3_
        from
        question_answer questionan0_
        left outer join
        answer answer1_
        on questionan0_.answer_id=answer1_.id
        left outer join
        review_form_question reviewform2_
        on questionan0_.review_form_question_id=reviewform2_.id
        where
        questionan0_.review_id=?
        order by
        questionan0_.position asc
        
    - question_answer의 review_id null로 변경
        
        Hibernate:
        update
        question_answer
        set
        review_id=null
        where
        review_id=?
        
    - question_answer , answer  삭제 → N번 반복!
        
        Hibernate:
        delete
        from
        question_answer
        where
        id=?
        
        Hibernate:
        delete
        from
        answer
        where
        id=?
        
    - review 삭제
        
        Hibernate:
        delete
        from
        review
        where
        id=?
        

### ReviewForm

- 회고 폼에 답변한 참여자 모두 찾기
    - 리팩토링 전
        
        ```sql
        select
                    review0_.id as id1_3_0_,
                    member1_.id as id1_1_1_,
                    review0_.created_at as created_2_3_0_,
                    review0_.updated_at as updated_3_3_0_,
                    review0_.is_private as is_priva4_3_0_,
                    review0_.likes as likes5_3_0_,
                    review0_.member_id as member_i7_3_0_,
                    review0_.review_form_id as review_f8_3_0_,
                    review0_.title as title6_3_0_,
                    member1_.created_at as created_2_1_1_,
                    member1_.updated_at as updated_3_1_1_,
                    member1_.is_admin as is_admin4_1_1_,
                    member1_.nickname as nickname5_1_1_,
                    member1_.profile_url as profile_6_1_1_,
                    member1_.social_id as social_i7_1_1_,
                    member1_.social_nickname as social_n8_1_1_ 
                from
                    review review0_ 
                inner join
                    member member1_ 
                        on review0_.member_id=member1_.id 
        				cross join
                    review_form reviewform2_ 
                where
                    review0_.review_form_id=reviewform2_.id 
                    and reviewform2_.code=?
        ```
        
    - 리팩토링 후
        
        ```sql
        select
                    member0_.id as id1_1_,
                    member0_.created_at as created_2_1_,
                    member0_.updated_at as updated_3_1_,
                    member0_.is_admin as is_admin4_1_,
                    member0_.nickname as nickname5_1_,
                    member0_.profile_url as profile_6_1_,
                    member0_.social_id as social_i7_1_,
                    member0_.social_nickname as social_n8_1_ 
                from
                    member member0_ 
                where
                    member0_.id in (
                        select
                            distinct review1_.member_id 
                        from
                            review review1_ 
                        where
                            review1_.review_form_id=?
                    )
        ```
        

### Template

- 템플릿 생성
    - 리팩토링 전
        - template 질문 생성 → 질문 개수만큼 반복
            
            ```sql
            insert
            into
            template_question
            (id, description, position, question_value)
            values
            (default, ?, ?, ?)
            ```
            
        - template 생성
            
            ```sql
            insert
            into
            template
            (id, created_at, updated_at, member_id, template_description, template_title, used_count)
            values
            (default, ?, ?, ?, ?, ?, ?)
            ```
            
        - template 질문에 template id update → 질문 개수만큼 반복
            
            ```sql
            update
            template_question
            set
            description=?,
            position=?,
            question_value=?
            where
            id=?
            ```
            
    - 리팩토링 후
        - template 생성
            
            ```sql
            insert
            into
            template
            (id, created_at, updated_at, member_id, template_description, template_title, used_count)
            values
            (default, ?, ?, ?, ?, ?, ?)
            ```
            
        - template 질문 생성 → 질문 개수만큼 반복
            
            ```sql
            insert
            into
            template_question
            (id, description, position, template_id, question_value)
            values
            (default, ?, ?, ?, ?)
            ```
            
- 템플릿 수정
    - orphan removal까지 적용!
    - 리팩토링 전
        - id로 템플릿 조회
            
            ```sql
            select
            template0_.id as id1_6_0_,
            template0_.created_at as created_2_6_0_,
            template0_.updated_at as updated_3_6_0_,
            template0_.member_id as member_i7_6_0_,
            template0_.template_description as template4_6_0_,
            template0_.template_title as template5_6_0_,
            template0_.used_count as used_cou6_6_0_
            from
            template template0_
            where
            template0_.id=?
            ```
            
        - (N+1) id로 template 질문 조회  → 전체 질문 개수만큼 반복
            
            ```sql
            select
            templatequ0_.id as id1_7_0_,
            templatequ0_.description as descript2_7_0_,
            templatequ0_.position as position3_7_0_,
            templatequ0_.question_value as question4_7_0_
            from
            template_question templatequ0_
            where
            templatequ0_.id=?
            ```
            
        - 새로 생성된 질문 insert → 생성된 질문 개수만큼 반복
            
            ```sql
            insert
            into
            template_question
            (id, description, position, question_value)
            values
            (default, ?, ?, ?)
            ```
            
        - template 수정
            
            ```sql
            update
            template
            set
            updated_at=?,
            member_id=?,
            template_description=?,
            template_title=?,
            used_count=?
            where
            id=?
            ```
            
        - 사전에 존재하던 질문 update → 수정된 질문 개수만큼 반복
            
            ```sql
            update
            template_question
            set
            description=?,
            position=?,
            question_value=?
            where
            id=?
            ```
            
        - template 질문에 template id update → 전체 질문 개수만큼 반복
            
            ```sql
            update
            template_question
            set
            template_id=?
            where
            id=?
            ```
            
    - 리팩토링 후
        - id로 템플릿 조회
            
            ```sql
            select
            template0_.id as id1_6_0_,
            template0_.created_at as created_2_6_0_,
            template0_.updated_at as updated_3_6_0_,
            template0_.member_id as member_i7_6_0_,
            template0_.template_description as template4_6_0_,
            template0_.template_title as template5_6_0_,
            template0_.used_count as used_cou6_6_0_
            from
            template template0_
            where
            template0_.id=?
            ```
            
        - template id로 template 질문 조회 → 1번으로 전체 다!
            
            ```sql
            select
            questions0_.template_id as template5_7_0_,
            questions0_.id as id1_7_0_,
            questions0_.id as id1_7_1_,
            questions0_.description as descript2_7_1_,
            questions0_.position as position3_7_1_,
            questions0_.template_id as template5_7_1_,
            questions0_.question_value as question4_7_1_
            from
            template_question questions0_
            where
            questions0_.template_id=?
            ```
            
        - 새로 생성된 질문 insert → 생성된 질문 개수만큼 반복
            
            ```sql
            insert
            into
            template_question
            (id, description, position, template_id, question_value)
            values
            (default, ?, ?, ?, ?)
            ```
            
        - 사전에 존재하던 질문 update → 수정된 질문 개수만큼 반복
            
            ```sql
            insert
            into
            template_question
            (id, description, position, template_id, question_value)
            values
            (default, ?, ?, ?, ?)
            ```
            
        - 삭제된 질문 delete → 삭제된 질문 개수만큼 반복
            
            ```sql
            delete
            from
            template_question
            where
            id=?
            ```
            
    
- 템플릿 삭제
    - 리팩토링 전
        - id로 템플릿 조회
            
            ```sql
            select
                    template0_.id as id1_6_0_,
                    template0_.created_at as created_2_6_0_,
                    template0_.updated_at as updated_3_6_0_,
                    template0_.member_id as member_i7_6_0_,
                    template0_.template_description as template4_6_0_,
                    template0_.template_title as template5_6_0_,
                    template0_.used_count as used_cou6_6_0_ 
                from
                    template template0_ 
                where
                    template0_.id=?
            ```
            
        - template question에 template_id null로 바꾸기
            
            ```sql
            update
                    template_question 
                set
                    template_id=null 
                where
                    template_id=?
            ```
            
            update
            template_question
            set
            template_id=null
            where
            template_id=?
            
        - id로 템플릿 삭제
            
            ```sql
            delete 
                from
                    template 
                where
                    id=?
            ```
            
    - 리팩토링 후
        - id로 템플릿 조회
            
            select
            template0_.id as id1_6_0_,
            template0_.created_at as created_2_6_0_,
            template0_.updated_at as updated_3_6_0_,
            template0_.member_id as member_i7_6_0_,
            template0_.template_description as template4_6_0_,
            template0_.template_title as template5_6_0_,
            template0_.used_count as used_cou6_6_0_
            from
            template template0_
            where
            template0_.id=?
            
            ```sql
            select
                    template0_.id as id1_6_0_,
                    template0_.created_at as created_2_6_0_,
                    template0_.updated_at as updated_3_6_0_,
                    template0_.member_id as member_i7_6_0_,
                    template0_.template_description as template4_6_0_,
                    template0_.template_title as template5_6_0_,
                    template0_.used_count as used_cou6_6_0_ 
                from
                    template template0_ 
                where
                    template0_.id=?
            ```
            
        - template id로 template question 조회
            
            select
            questions0_.template_id as template5_7_1_,
            questions0_.id as id1_7_1_,
            questions0_.id as id1_7_0_,
            questions0_.description as descript2_7_0_,
            questions0_.position as position3_7_0_,
            questions0_.template_id as template5_7_0_,
            questions0_.question_value as question4_7_0_
            from
            template_question questions0_
            where
            questions0_.template_id=?
            
            ```sql
            select
                    questions0_.template_id as template5_7_1_,
                    questions0_.id as id1_7_1_,
                    questions0_.id as id1_7_0_,
                    questions0_.description as descript2_7_0_,
                    questions0_.position as position3_7_0_,
                    questions0_.template_id as template5_7_0_,
                    questions0_.question_value as question4_7_0_ 
                from
                    template_question questions0_ 
                where
                    questions0_.template_id=?
            ```
            
        - template question id로 template question 삭제 → 질문 개수만큼 반복 ( orphan removal을 위해 어쩔수 없다 )
            
            ```sql
            delete 
                from
                    template_question 
                where
                    id=?
            ```
            
        - id로 템플릿 삭제