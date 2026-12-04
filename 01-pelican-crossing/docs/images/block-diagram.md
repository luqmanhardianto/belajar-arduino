       +----------------+
       |  Push Button   |
       | Request Input  |
       +--------+-------+
                |
                v
       +----------------+
       |  Arduino Uno   |
       |                |
       | Read Input     |
       | State Machine  |
       | Timing Control |
       +--+--+--+--+----+---+
          |  |  |       |   |
          v  v  v       v   v
        Vehicle LEDs   Pedestrian LEDs
        R / Y / G        R / G