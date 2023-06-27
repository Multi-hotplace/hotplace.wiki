INSERT INTO SHOP VALUES (1, '백다방', '카페', '010-0000-0000', 100000, 100000);
INSERT INTO SHOP VALUES (2, '스타벅스', '카페', '010-0000-0001', 100001, 100001);
INSERT INTO SHOP VALUES (3, '공차', '카페', '010-0000-0002', 100002, 100002);
INSERT INTO SHOP VALUES (4, '이디야', '카페', '010-0000-0003', 100003, 100003);
INSERT INTO SHOP VALUES (5, '투썸플레이스', '카페', '010-0004-0004', 100004, 100004);
INSERT INTO SHOP VALUES (6, '메가커피', '카페', '010-0000-0005', 100005, 100005);
INSERT INTO SHOP VALUES (7, '하삼동커피', '카페', '010-0000-0006', 100006, 100006);
INSERT INTO SHOP VALUES (8, '요거프레소', '카페', '010-0000-0007', 100007, 100007);
INSERT INTO SHOP VALUES (9, '달콤커피', '카페', '010-0000-0008', 100008, 100008);
INSERT INTO SHOP VALUES (10, '할리스커피', '카페', '010-0000-0009', 100009, 100009);
----------------------------------------------------------------------------------------
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다1', 1, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다2', 2, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다3', 3, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다4', 4, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다5', 5, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다6', 6, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다7', 7, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다8', 8, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다9', 9, 5);
INSERT INTO SHOPREVIEW VALUES (SRE_SEQUENCE.NEXTVAL, 1, '맛있다10', 10, 5);
----------------------------------------------------------------------------------------
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 1, 2, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 2, 3, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 3, 1, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 2, 1, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 3, 2, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 1, 2, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 2, 3, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 3, 1, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 2, 1, 0);
INSERT INTO MAIL (MAIL_NUM, TITLE, CONTENT, SENDER_NUM, RECIPIENT_NUM, REA_DFLAG)
VALUES (MAI_SEQUENCE.NEXTVAL, '쪽지 테스트', '테스트용 쪽지 입니다.', 3, 2, 0);
----------------------------------------------------------------------------------------
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '안녕하세요' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '감사합니다' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '잘지내세요' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '다음에 뵙겠습니다' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '뭐하시나요' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '안녕히 계세요' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '좋은 말씀 감사합니다' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '다음에 또 봬요' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '언제 밥한끼 해요' || not_sequence.nextval, 1);
insert into notice(num, title, content, writer_num) values(not_sequence.nextval, 'title' || not_sequence.nextval, '그럼 다음에..' || not_sequence.nextval, 1);
------------------------------------------------------------------
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '안녕하세요' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '감사합니다' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '잘지내세요' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '다음에 뵙겠습니다' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '뭐하시나요' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '안녕히 계세요' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '좋은 말씀 감사합니다' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '다음에 또 봬요' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '언제 밥한끼 해요' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
insert into event(num, title, content, writer_num, deadline) values(eve_sequence.nextval, 'title' || eve_sequence.nextval, '그럼 다음에..' || eve_sequence.nextval, 1, sysdate+eve_sequence.nextval);
-------------------------------------------------------------
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '안녕하세요' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '감사합니다' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '잘지내세요' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '다음에 뵙겠습니다' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '뭐하시나요' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '안녕히 계세요' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '좋은 말씀 감사합니다' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '다음에 또 봬요' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '언제 밥한끼 해요' || faq_sequence.nextval);
insert into faq(num, title, content) values(faq_sequence.nextval, 'title' || faq_sequence.nextval, '그럼 다음에..' || faq_sequence.nextval);
------------------------------------------------------------------
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '3', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '3', '3', '강남구', 
TO_DATE('2023-07-25 06:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '4', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '4', '강남구', 
TO_DATE('2023-07-26 06:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '5', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '5', '강남구', 
TO_DATE('2023-07-27 13:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '6', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '6', '강남구', 
TO_DATE('2023-07-28 15:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '7', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '7', '강남구', 
TO_DATE('2023-07-29 16:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '8', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '8', '강남구', 
TO_DATE('2023-08-01 18:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '9', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '9', '강남구', 
TO_DATE('2023-07-23 18:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '10', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '2', '10', '강남구', 
TO_DATE('2023-07-22 17:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '3', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '2', '2', '강남구', 
TO_DATE('2023-06-28 18:30:00','YYYY-MM-DD HH24:MI:SS'));
insert into party(party_num, writer_num, title, content, 
applicants, max, place, time_limit)
values(par_sequence.nextval, '4', 'title'||par_sequence.nextval, 
'content'||par_sequence.nextval, '0', '2', '강남구', 
TO_DATE('2023-06-28 18:30:00','YYYY-MM-DD HH24:MI:SS'));
------------------------------------------------------------------
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '1', '4', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '1', '5', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '1', '6', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '8', '7', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '8', '8', '자기소개'||app_sequence.nextval, '0');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '8', '9', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '1', '5', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '1', '6', '자기소개'||app_sequence.nextval, '1');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '1', '7', '자기소개'||app_sequence.nextval, '2');
insert into applicants(applicants_num, party_num, user_num, comments, status)
values(app_sequence.nextval, '4', '7', '자기소개'||app_sequence.nextval, '0');
------------------------------------------------------------------
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '8', '7', '8', '후기'||mre_sequence.nextval, '2');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '8', '7', '9', '후기'||mre_sequence.nextval, '3');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '8', '8', '7', '후기'||mre_sequence.nextval, '4');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '8', '8', '9', '후기'||mre_sequence.nextval, '5');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '8', '9', '7', '후기'||mre_sequence.nextval, '3');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '8', '9', '8', '후기'||mre_sequence.nextval, '5');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '1', '3', '4', '후기'||mre_sequence.nextval, '5');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '1', '3', '5', '후기'||mre_sequence.nextval, '5');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '1', '3', '6', '후기'||mre_sequence.nextval, '5');
insert into memberreview(memberreview_num, party_num, user_num, writer_num, content, rated)
values(mre_sequence.nextval, '10', '3', '6', '후기'||mre_sequence.nextval, '5');