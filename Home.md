`<MuiTextField
                className={classes.textBox}
                name="email"
                // label="Email Address"
                InputLabelProps={{ shrink: true }}
                placeholder="Email Address"
                value={email}
                onChange={(e: {
                  target: { value: React.SetStateAction<string> };
                }) => setEmail(e.target.value)}
                InputProps={{
                  endAdornment: (
                    <InputAdornment position="end">
                      <IconButton
                        aria-label="toggle email"
                        edge="end"
                      >
                        <img
                          alt="Email"
                          style={{ width: 20, height: 16 }}
                          src={iconEmail}
                        />
                      </IconButton>
                    </InputAdornment>
                  )
                }}
                validators={['required', 'isEmail']}
                errorMessages={['Email is required', 'Email is not valid']}
                variant="outlined"
                fullWidth
              />`
