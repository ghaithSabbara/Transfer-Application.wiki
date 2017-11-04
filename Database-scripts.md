- Create transfer database in Postgresql.
- Create ACCOUNT Table in transfer database:
CREATE TABLE public.account
(
  id bigint NOT NULL,
  balance numeric,
  CONSTRAINT "accountPK" PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
- INSERT INTO account VALUES (1, 1000);
  INSERT INTO account VALUES (2, 1000);