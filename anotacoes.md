## cineflix 
---
Criei a formatação da tabela:
```sql
CREATE TABLE cineflix(
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    duracao INT NOT NULL DEFAULT 0,
    nota NUMERIC(10,2) NOT NULL
);
```
![alt text](image.png)

---
Adicionado as informaçoes e dados que estam dentro da tabela:
```sql
INSERT INTO filmes (nome, duracao, nota) VALUES
('Bingo: The King of the Mornings', 113, 3.9),
('Gemma Bovery', 99, 3.0),
('O Espetacular Homem-Aranha 2', 142, 3.3),
('Os Vingadores', 143, 2.7),
('Larry Crowne', 98, 4.9),
('Titanic', 195, 4.8),
('10 coisas que eu odeio em você', 97, 4.1),
('Toy Story', 81, 4.5),
('Shrek', 90, 4.7),
('Frozen', 102, 4.2),
('O Rei Leão', 118, 4.9),
('Gnomeu e Julieta', 84, 3.0),
('Carros 2', 106, 3.2),
('Alvin e os Esquilos: Naufragados', 83, 2.7),
('As Branquelas', 109, 4.3),
('Penguins of Madagascarx', 92, 3.6),
('Barbie: Escola de Princesas', 81, 4.1),
('Cada um Tem a Gêmea que Merece', 91, 4.4),
('Click', 108, 4.2),
('Meninas Malvadas', 98, 4.6);
```
![alt text](image-2-1.png)

---
Para a formatação completa vizualmente utilizamos:
```sql
SELECT * FROM filmes;
```
![alt text](image-4.png)

---
Para atualizarmos as notas:
```sql
UPDATE cineflix --autalizar dados
SET nota = 5 WHERE id = 1;
UPDATE cineflix
SET nota = 4 WHERE id = 2;
UPDATE cineflix
SET nota = 4.6 WHERE id = 3;
UPDATE cineflix
SET nota = 4.5 WHERE id = 4;
UPDATE cineflix
SET nota = 3.5 WHERE id = 5;
```
---
Para analisarmos a atualização das notas:
```sql
SELECT * FROM cineflix
```
---
Para a parte final onde deletamos:
```sql
DELETE FROM cineflix WHERE id=1;
DELETE FROM cineflix WHERE id=2;
DELETE FROM cineflix WHERE id=3;
DELETE FROM cineflix WHERE id=4;
DELETE FROM cineflix WHERE id=5;
```