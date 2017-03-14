- Hero

          - Name
          - Health points
          - Mana points
          - Deck

- Card (abstract)

          - Name
          - Mana cost
          - virtual GetInfo()
          - virtual Action()

    - Creature

                    - Health points
                    - Attack

    - MagicCard

                    - Description

- Game

          - Players
          - TurnIndicator
          - Winner
          - Field - all creatures on the field and the remaining health points for each one
          - Attack
          - Turn
          - IsOver()

- Deck

          - AddCard()
          - GetCard()
          - RemoveCard()
          - Cards
          - Hand
          - PrintHand()